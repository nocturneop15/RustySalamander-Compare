# RustySalamander-Compare

Compare: a plugin for [RustySalamander](https://github.com/nocturneop15/RustySalamander). Compares two files side by side, or two folders in the two panels, with the differences marked.

## Install

In RustySalamander 0.9.23-beta or later: Settings → Plugins, select **Compare**, **Install**. The program's update check offers newer releases.

By hand: close RustySalamander and unzip `compare-<version>-api<interface>.zip` from a release into the `plugins` folder next to `rustysalamander.exe` (it holds the folder `compare`).

## Build

Windows, the GNU Rust toolchain and WinLibs MinGW-w64 (as RustySalamander; `rust-toolchain.toml` picks the target). The program's shared crates (`sal-plugin-api`, `sal-ui`, `sal-window`, `sal-core`) come from the RustySalamander repository, at the release tag named in `Cargo.toml`.

```powershell
. .\env.ps1
cargo test
.\package.ps1        # target\release\dist: the plugin folder and its release zip
```

Releases are tagged `compare-v<version>`, with the zip `compare-<version>-api<interface>.zip` attached; the changes are in [CHANGELOG.md](CHANGELOG.md).

## License

GNU General Public License, version 2 or (at your option) any later version. See [LICENSE](LICENSE).
