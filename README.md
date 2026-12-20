# Katam Windows x64 patch

This source patch lets you build [jiangzhengwenjz/katam](https://github.com/jiangzhengwenjz/katam) as a native Windows x64 application using MSVC and SDL3.

> **Copyright and game data**
>
> This repository provides a source patch, build instructions, and checksums. It contains no game ROM, extracted game assets, or prebuilt executable, and provides no ROM download links. To play, you must supply your own legally obtained copy of *Kirby & The Amazing Mirror* (USA).
>
> This is an unofficial project, unaffiliated with Nintendo or HAL Laboratory. All game copyrights and trademarks belong to their respective owners.

[Download the patch ZIP](https://github.com/Hare80/katam-windows/archive/refs/heads/main.zip) · [Patch file](https://raw.githubusercontent.com/Hare80/katam-windows/main/katam-windows.patch) · [Checksums](https://raw.githubusercontent.com/Hare80/katam-windows/main/SHA256SUMS) · [Required upstream revision](https://github.com/jiangzhengwenjz/katam/commit/7d969fbce14fdc838d2c1ea01389717fb96c3189)

## Requirements

The default Windows build needs no ROM, emulator, or GBA toolchain. Install the following tools on 64-bit Windows.

- Git for Windows
- Visual Studio 2022 or later with **Desktop development with C++**, the MSVC x64 tools, and the Windows SDK
- CMake 3.25 or later and Ninja, both available with Visual Studio
- vcpkg, with setup instructions below

## Apply the patch

Extract the ZIP and open PowerShell in the directory containing `katam-windows.patch` and `SHA256SUMS`. You can also start from a clone of this patch repository. The commands below verify the patch and create a new `katam` subdirectory.

```powershell
$expected = ((Get-Content .\SHA256SUMS | Select-String '  katam-windows\.patch$').Line -split ' ')[0]
if ((Get-FileHash .\katam-windows.patch -Algorithm SHA256).Hash -ne $expected) { throw "Patch checksum mismatch" }

git clone -c core.autocrlf=false https://github.com/jiangzhengwenjz/katam.git katam
if ($LASTEXITCODE) { throw "Clone failed" }
Set-Location .\katam
git switch --detach 7d969fbce14fdc838d2c1ea01389717fb96c3189
if ($LASTEXITCODE) { throw "Upstream revision unavailable" }

git apply --check --whitespace=error-all ..\katam-windows.patch
if ($LASTEXITCODE) { throw "Patch check failed" }
git apply --whitespace=error-all ..\katam-windows.patch
if ($LASTEXITCODE) { throw "Patch application failed" }
```

The patch targets commit `7d969fbce14fdc838d2c1ea01389717fb96c3189` (tree `a01524ceb44b6d315410deb6dfc597b4af4ed2c3`). The latest upstream branch may differ. If you already have a clean checkout of that commit, run the two `git apply` commands there, adjusting the path to the patch as needed.

## Build for Windows

Continue in the patched `katam` directory. If you already have a standalone vcpkg installation, set `$env:VCPKG_ROOT` to its directory and run the last command. The first build downloads dependencies.

```powershell
git clone https://github.com/microsoft/vcpkg.git ..\vcpkg
if ($LASTEXITCODE) { throw "vcpkg clone failed" }
git -C ..\vcpkg switch --detach 10541e317a660f4165ba4ac2851ab54a8d4577b1
if ($LASTEXITCODE) { throw "vcpkg revision unavailable" }
..\vcpkg\bootstrap-vcpkg.bat -disableMetrics
if ($LASTEXITCODE) { throw "vcpkg bootstrap failed" }
$env:VCPKG_ROOT = (Resolve-Path ..\vcpkg).Path
.\port\package_windows.bat
```

Run **`port\dist\Katam-Windows.exe`** and select your US game image when prompted. The program verifies the game data and caches it for your Windows account. The executable links SDL3 and the C runtime statically.

| Build | Command from the patched project root | Local output |
| --- | --- | --- |
| Default, prompts for game data | `.\port\package_windows.bat` | `port\dist\Katam-Windows.exe` |
| Personal use, embeds your local game data | `.\port\package_windows.bat play` | `port\dist\Katam-Play.exe` |
| Development and testing | `.\port\build_msvc.bat build` | `port\bin\katam_port.exe` and runtime libraries |

The personal build and automated tests also require Python 3.9 or later and your own US game image at `katam\baserom.gba`. Keep game data, builds that embed it, and save files private.

| Expected game image | Value |
| --- | --- |
| Region and game code | USA, `B8KE` |
| Size | 16 MiB |
| SHA-1 | `274b102b6d940f46861a92b4e65f89a51815c12c` |

## Controls and saves

| Action | Keyboard |
| --- | --- |
| Move | Arrow keys |
| Jump | X |
| Attack or inhale | Z |
| L / R | A / S |
| Start or pause | Enter |
| Select | Backspace |
| Toggle fullscreen | F11 |
| Quit | Esc |

SDL3 gamepads are also supported. Open `%LOCALAPPDATA%\KatamWindows` in File Explorer to find `katam.sav` and its backup, `katam.sav.bak`. Close the game before moving or replacing either file.

## Tests and compatibility

Run these commands in an x64 Developer PowerShell from the patched project root. The tests use temporary saves. The last two commands each require the corresponding executable from the build table above.

```powershell
.\port\build_msvc.bat build
ctest --test-dir port\build -j 3 --output-on-failure
py -3 port\tools\test_rooms.py --full --jobs 4
py -3 port\tools\test_windows.py --exe port\dist\Katam-Windows.exe --full
py -3 port\tools\test_windows.py --exe port\dist\Katam-Play.exe --embedded --full
```

Builds have been tested on Windows 11 x64 with MSVC 19.44 and 19.50. The vcpkg baseline selects SDL3 3.4.16. Windows 10, ARM64, and physical gamepads remain unverified. The port supports single-player gameplay with computer-controlled teammates. GBA link-cable multiplayer is unavailable. Automated room tests check stability and cover selected interactions. They do not establish that every route can be completed.

See `docs/port/ARCHITECTURE.md` in the patched project for implementation details and test coverage. To verify the original GBA build, follow the upstream `INSTALL.md` and run `make compare -j6`.
