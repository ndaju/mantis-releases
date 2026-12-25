# Mantis Releases

Release channel for **Mantis**. `MantisLoader` asks this repository for its newest release on
every launch: when the latest version is already installed it opens the installed copy, otherwise
it downloads and installs the latest release, then opens it.

## Downloads

| Asset | Platform | Purpose |
| --- | --- | --- |
| `MantisLoader.exe` | Windows | loader (Rust, no WebView needed) |
| `MantisLoader-linux-x64` | Linux | loader for Sober (Roblox Android under `org.vinegarhq.Sober`) |
| `Mantis-win-x64.zip` | Windows | payload installed by the loader: `mantis.exe`, `bin\MantisModule.dll`, `bin\RobloxPlayerBeta.dll` |
| `Mantis-linux-x64.tar.gz` | Linux | payload installed by the loader: `libmantis_module.so`, `decompiler-linux` |

The loader reads the newest release of this repository (`releases/latest`) and picks the asset for
its platform.

## Install directories

- Windows: `%LOCALAPPDATA%\Mantis` (launches `mantis.exe`)
- Linux: `~/.local/share/Mantis` (copies the module + decompiler into
  `~/.var/app/org.vinegarhq.Sober/data/sober` and starts Sober with
  `LD_PRELOAD=/var/data/sober/libmantis_module.so`)

The installed version is recorded in `.version` inside the install directory.
