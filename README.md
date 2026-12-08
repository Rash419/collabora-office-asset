# collabora-office-asset

Pre-built Collabora Office assets for the
[collabora-office](https://aur.archlinux.org/packages/collabora-office) AUR
package, built on GitHub Actions.

## What this builds

A GitHub Actions workflow builds a tagged cp-26.04 monorepo release and
publishes the result as a GitHub release asset:

- `collabora-office-<tag>-x86_64.tar.zst` - the full desktop payload: the Qt
  app, the engine runtime and the Collabora Office branding as a single
  `usr/` tree, without the bundled dictionaries and bundled fonts (the app
  uses system hunspell dictionaries and system fonts). The AUR package only
  unpacks this tarball.
- `system-libraries.txt` - the libraries the payload loads from outside
  itself. This is the list the AUR package's `depends` has to cover.

## How it builds

Everything comes from the `distro/collabora/co-26.04` branch of the monorepo.
The engine is the `engine/` subtree of that same branch, so one clone covers
both halves.

The bytes come from the read-only GitHub mirror and the authority comes from
Gerrit. Gerrit says which tag to build and which commit that tag is; the
mirror serves the clone, at around 11 MiB/s against the minute or more Gerrit
spends counting objects before it sends anything. The build then checks the
clone's `HEAD` against the commit Gerrit reported. git is content addressed,
so a matching `HEAD` means the same tree, and a mirror that disagreed would
stop the build rather than get built. If the mirror does not carry the tag
yet, the clone falls back to Gerrit.

Two jobs:

1. **resolve-tag** works out which tag to build and skips the build when the
   release for that tag already has the desktop tarball.
2. **build** (an `archlinux:base-devel` container on an `ubuntu-24.04`
   runner) clones the monorepo at the tag, builds `engine/` with the
   `CPLinux-LOKit` distro config, configures the online/Qt side against
   the engine build tree (`--with-lo-builddir`),
   builds it, installs it into a staging tree, adds the engine runtime,
   strips the binaries, checks the result and uploads the desktop tarball.

Ubuntu is only the machine GitHub hands out; there is no Arch runner. Every
step runs inside the Arch container, so the Qt and nss sonames the app links
against are the ones Arch users have installed.

### Picking the tag

Not every `cp-26.04*` tag is on the release branch. `cp-26.04.1-4` and the
whole `cp-26.04.2` series are not, and no branch on Gerrit contains them, so
taking the newest tag by version alone would build a commit that is not on
the branch this package tracks.

Answering "is this tag on the branch" needs the commit graph rather than the
tag list. A filtered fetch of the graph from Gerrit runs for many minutes, so
the question goes to the mirror instead, which answers it in one request per
tag: `compare/<branch>...<tag>` reports `identical` or
`behind` for a tag the branch contains, and `diverged` for one it does not.
The tag names and the commit each one points at still come from Gerrit, and
the mirror's answer is only accepted when it agrees with Gerrit about where
the tag points.

The mirror can only lag, and a branch moves forward, so a tag the mirror
calls an ancestor is an ancestor on Gerrit too. A lagging mirror can delay a
release by a day. It cannot point the build at the wrong commit.

### Why the app links the engine's poco

The Qt app links the poco static libraries the engine builds in its workdir.
Without them, `configure` falls back to the system poco, which breaks for
users whenever Arch bumps the poco soname. There is no poco package on the
build host and no poco runtime dependency in the package, and the build fails
if `configure` reports the fallback rather than the engine's own poco.

### Why not the flatpak distro config

`CPLinuxQtFlatpak.conf` is the distro config for the Qt desktop app, so it
looks like the closer match, but it takes curl, expat, fontconfig, freetype,
graphite, harfbuzz, hunspell, icu, lcms2, libpng, libtiff, libwebp, libxml,
mythes, nss, openssl and zstd from the system. A flatpak runtime pins all of
those. A prebuilt tarball on Arch does not, so each one would be a soname
that can move out from under an installed package. `CPLinux-LOKit` builds
most of them internally, which is what keeps `system-libraries.txt` short.

### Branding

The branding comes from the monorepo tree, from cp-26.04.6-1 on. The online
side is configured with `--disable-server`, as the flatpak build is, and a
release build without the server applies the Collabora Office theme from
`browser/branding` by itself. The welcome slideshow comes from
`browser/welcome-slideshow`, and the engine installs its own widget theme as
`share/theme_definitions/collabora`. The payload check fails the build if
any of these is missing.

Older tags took the branding from the `collabora-office-brand` tarball
pinned in `qt/flatpak/com.collaboraoffice.Office.json`. This workflow does
not download it any more, so a build of one of those tags stops at the
payload check.

## Triggering a build

Go to **Actions > Build Release Assets > Run workflow**. You can specify a
source tag, or leave it empty to take the newest tag on
`distro/collabora/co-26.04`. A tag named by hand is built as given, without
the branch check, which is how a tag that is not on the branch can still be
built.

Scheduled builds run daily and skip when the release for the latest tag
already has the desktop tarball. To rebuild a tag that already has one, for
instance after a Qt update, run the workflow with **force** set.

## Using in the PKGBUILD

Point `source=()` at the desktop tarball from a release of this repo:

```bash
source=("collabora-office-<tag>-x86_64.tar.zst::https://github.com/Rash419/collabora-office-asset/releases/download/<tag>/collabora-office-<tag>-x86_64.tar.zst")

package() {
    cp -a "$srcdir/usr" "$pkgdir/"
}
```

The release notes carry the `sha256sums` line to paste in. Take `depends`
from `system-libraries.txt` on the release: the package cannot work that out
for itself the way a source build would, because there is nothing to compile.
Three entries do not show up there and still belong in the list - cups and
dbus are loaded at run time rather than linked, and fontconfig is there for
`/etc/fonts` and `fc-cache`, since the payload carries its own
`libfontconfig-lo`.

## Engine build configuration

The engine uses `--with-distro=CPLinux-LOKit` which loads flags from
`engine/distro-configs/CPLinux-LOKit.conf` in the monorepo source. Key settings:

- `--enable-mergelibs=more` - single merged library for performance
- `--enable-release-build`
- `--disable-gui` / `--disable-gtk3` / `--disable-qt5` - headless LOKit build
- `--without-java`
- `--enable-python=internal`
- Most system libraries built internally (`--without-system-*`)
- `--with-external-dict-dir=/usr/share/hunspell` and the matching hyphenation
  and thesaurus directories, so the app reads what the system has

Overrides applied by the workflow:

- `--without-package-format` and `--disable-epm` - only instdir is needed,
  not deb or rpm
- `--with-system-nss` - matches the documented 26.04 Linux desktop build
- `--disable-symbols` - keeps the tarball small
- `--disable-sal-log` - not needed for release builds
- `--disable-noto-font`, `--without-fonts` and `--without-myspell-dicts` -
  the app reads system fonts through fontconfig and system hunspell
  dictionaries, so these are left out of the build as well as out of the
  payload

## What the build checks before publishing

The build job runs four checks on the staging tree, so a payload that cannot
work does not reach the AUR:

- The payload carries the Collabora Office theme, the welcome slideshow and
  the engine's widget theme.
- Every library the payload needs is either inside the payload or installed
  on the build host, which covers what the package depends on. Anything else
  fails the build.
- The engine starts and reports its version.
- The engine converts a document to PDF. This is worth its own check because
  the engine is built `--with-system-nss`, and the tree carries a target that
  refuses system nss for the server build on the grounds that it breaks PDF
  export inside a jail. The desktop app runs no jail, and this is what says
  so.

One library shows up as reached by soname alone: `libcairo-lo.so.2` keeps the
fontconfig build directory in its runpath, so it cannot reach
`libfontconfig-lo` itself, and gets it from the merged library instead. The
check reports that rather than failing on it.
