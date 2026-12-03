# Release packaging

`make-release-bundle.sh` assembles the `.tar.xz` release assets (compatible with
[Gcenx/macOS_Wine_builds](https://github.com/Gcenx/macOS_Wine_builds) and the
`homebrew-wine` casks) from an installed MacPorts wine port.

The ports in `macports-wine` install into a normal `/opt/local` prefix. The
release assets, however, are self-contained `.app` bundles that must run on
machines without MacPorts. This script bridges the two:

1. copies the wine binaries and runtime tree into `Wine <Flavour>.app`;
2. resolves the transitive closure of the dylibs wine `dlopen`s at runtime
   (gnutls, freetype, SDL2, Vulkan/MoltenVK, pcap, inotify, …) — these do not
   appear in `otool -L` output, so they are listed explicitly;
3. bundles `MoltenVK` and rewrites the Vulkan ICD to a bundle-relative path;
4. bundles `GStreamer.framework` runtime-only (drops headers, static archives
   and pkgconfig);
5. rewrites every `/opt/local` reference in every Mach-O — `LC_LOAD_DYLIB`,
   `LC_ID_DYLIB` and `LC_RPATH` — to `@loader_path`-relative form, and re-signs
   modified Mach-O files ad-hoc;
6. strips the PE modules with `llvm-strip`;
7. **verifies** that zero absolute `/opt/local` references remain, and fails
   if any do;
8. produces `<flavour>-<version>-osx64.tar.xz` and prints its sha256.

## Requirements

- the port installed with the default variants, e.g.
  `sudo port -N install wine-devel +gstreamer`
- Xcode command line tools (`otool`, `install_name_tool`, `codesign`)
- `llvm-mingw` (from `macports-wine`) for `llvm-strip`
- `xz`, `python3`

## Usage

```sh
./packaging/make-release-bundle.sh --flavour wine-devel --version 11.23
```

```
Options:
  --flavour NAME    wine-devel | wine-stable | wine-staging   (default: wine-devel)
  --version VER     version string, e.g. 11.23               (default: from port)
  --prefix PATH     MacPorts prefix                          (default: /opt/local)
  --outdir PATH     where to write the .tar.xz               (default: $PWD)
  --keep            keep the intermediate bundle tree
```

## Verifying the result

The script refuses to emit a tarball that still references the build prefix.
To check a bundle by hand:

```sh
otool -l "Wine Devel.app/Contents/Resources/wine/bin/wine"
# every dependency should be /usr/lib, /System, @loader_path or @rpath

# then run it with the build prefix out of the environment
env -i HOME="$HOME" PATH=/usr/bin:/bin:/usr/sbin:/sbin \
    WINEPREFIX=/tmp/wp "Wine Devel.app/Contents/Resources/wine/bin/wine" cmd /c ver
```

## Notes

- Wine `dlopen`s most of its optional dependencies by name rather than linking
  them, so `otool -L` alone is not sufficient to find what must be bundled.
  `DLOPEN_ROOTS` at the top of the script is the list to extend if a new
  `--with-*` option is added to the Portfile.
- The `Contents/MacOS/wine` launcher and `Contents/Resources/winehq.icns` icon
  are reused from an already-installed `Wine *.app` in `/Applications` when one
  is present. If none is found the script writes a minimal shell launcher so the
  `.app` is still valid for Finder.
- The `Contents/Resources/start/bin/` helpers (`appdb`, `winehelp`) are
  required by the Homebrew casks, which link them into `bin/`. The script writes
  minimal self-contained versions.
