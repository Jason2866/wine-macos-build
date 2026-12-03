# wine-macos-build

GitHub Actions workflow to build Wine on macOS ARM (`macos-15` Apple Silicon) using MacPorts and the [macports-wine](https://github.com/Jason2866/macports-wine) overlay.

## Usage

Trigger the **Build Wine (macOS ARM)** workflow manually via **Actions → Build Wine (macOS ARM) → Run workflow**:

- **wine_port**: Choose `wine-devel` (default), `wine-stable`, or `wine-staging`.
- **macports_wine_repo**: Overlay repository (defaults to `Jason2866/macports-wine`).
- **macports_wine_ref**: Branch or tag of `macports-wine` (defaults to `main`).
- **create_release**: Set to `true` to also publish a GitHub Release with the `.tar.xz` `.app` bundle archive.

The workflow also runs automatically on a weekly schedule (Sundays at 03:00 UTC) and publishes a release, and on pushes to `main` touching the workflow or `packaging/**`.

## Build Process

Following [macports-wine](https://github.com/Jason2866/macports-wine):

1. Installs Rosetta 2 (if not already present) and the latest MacPorts release for macOS Sequoia.
2. Configures `build_arch x86_64` in `/opt/local/etc/macports/macports.conf` for Apple Silicon compatibility.
3. Clones `macports-wine` into `/opt/macports-wine` and registers `file:///opt/macports-wine` in `/opt/local/etc/macports/sources.conf`.
4. Runs `sudo port -v sync` and `sudo port -N install <wine_port>`.
5. Runs [packaging/make-release-bundle.sh](packaging/make-release-bundle.sh) to assemble a self-contained `Wine <Flavour>.app` bundle (with `@loader_path`-relocated dylibs, MoltenVK, runtime GStreamer.framework, and stripped PE modules) into `<flavour>-<version>-osx64.tar.xz`.
