# spacelab-builds

Experimental Windows x86-64 builds of [zerosize-audio/spacelab](https://github.com/zerosize-audio/spacelab).

## Latest Build

- **Version:** `v0.1.6`
- **Upstream commit:** [`c048603`](https://github.com/zerosize-audio/spacelab/commit/c04860372bf63042424425ba836ce8a2c79df389) + Win32 `HWND` GUI backend in Blood
- **Target:** Windows x86-64 (`x86_64-pc-windows-msvc` for `SpaceLab.clap`, `x86_64-w64-mingw32` static for `SpaceLab.vst3`)
- **Download:** [`dist/SpaceLab-windows-x86_64.zip`](https://github.com/cwmoriarty/spacelab-builds/raw/main/dist/SpaceLab-windows-x86_64.zip)

## Notes

- **Win32 GUI:** Includes a native Win32 `HWND` / GDI (`StretchDIBits`) editor backend written in Blood (`src/gui.blood`), driving SpaceLab's software panel/cable renderer at 30 fps with mouse + Shift fine-control support.
- **Experimental / Untested on Windows:** Cross-compiled on Linux using Blood 0.0.22 (`--target windows-x64`), `lld-link` with Windows SDK/CRT libraries (`xwin`), and `clap-wrapper` for VST3. Not yet tested on Windows hardware.
- **Runtime requirement:** `SpaceLab.clap` links against the standard Microsoft Visual C++ Redistributable (`VCRUNTIME140.dll`) and Windows UCRT.

## Install (Windows x86-64)

1. Unpack `SpaceLab-windows-x86_64.zip`.
2. Copy `SpaceLab.clap` and the `SpaceLab.clap.assets` folder to `C:\Program Files\Common Files\CLAP\` (or `%LOCALAPPDATA%\Programs\Common\CLAP\`).
3. *(Optional)* Copy `SpaceLab.vst3` to `C:\Program Files\Common Files\VST3\`. The VST3 wrapper loads `SpaceLab.clap`, so `SpaceLab.clap` must be installed too.
