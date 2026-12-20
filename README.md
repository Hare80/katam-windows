# Katam Windows 原生移植补丁

本仓库只发布 `katam-windows.patch`、应用说明和校验信息。请先取得 [jiangzhengwenjz/katam](https://github.com/jiangzhengwenjz/katam) 的指定版本，再应用补丁，即可用 MSVC 构建 Windows x64 原生程序。仓库不提供完整上游源码、游戏镜像、资源包、存档或预编译程序。

[下载补丁](https://raw.githubusercontent.com/Hare80/katam-windows/main/katam-windows.patch) · [下载补丁仓库 ZIP](https://github.com/Hare80/katam-windows/archive/refs/heads/main.zip) · [上游基线](https://github.com/jiangzhengwenjz/katam/commit/7d969fbce14fdc838d2c1ea01389717fb96c3189)

## 1. 准备构建环境

- 64 位 Windows、Git for Windows、Visual Studio 2022 或更新版本的 C++ 桌面开发工具和 Windows SDK。
- CMake 3.25 以上、Ninja 和 vcpkg。可以使用 Visual Studio 随附的 CMake 和 Ninja。下文包含安装独立 vcpkg 的命令。
- 运行游戏需要自己持有的美版 B8KE 游戏文件。编译默认目标无需游戏文件、GBA 编译器或模拟器。

## 2. 应用补丁

下载并解压上方 ZIP，在包含 `katam-windows.patch` 和 `SHA256SUMS` 的目录中打开 PowerShell。已有补丁仓库的本地副本时可直接在该目录中操作。使用一个没有同名 `katam` 子目录的工作目录。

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

目标提交为 `7d969fbce14fdc838d2c1ea01389717fb96c3189`，对应文件树 `a01524ceb44b6d315410deb6dfc597b4af4ed2c3`。上游默认分支会继续变化。若已检出这一提交，可在干净工作区内直接使用上面两条 `git apply` 命令，并按实际情况调整补丁文件路径。

## 3. 编译 Windows x64 版本

在上一步的 `katam` 目录中执行下列命令。已有独立 vcpkg 时，直接将 `VCPKG_ROOT` 设为其安装目录，再执行最后一条命令。第一次构建需要联网下载依赖。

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

默认输出为 `port\dist\Katam-Windows.exe`。SDL3 和 C 运行库已静态链接。首次启动时选择本地美版游戏文件，程序会校验资源并缓存到当前 Windows 账户。

| 本地构建命令 | 输出 | 用途 |
| --- | --- | --- |
| `port\package_windows.bat` | `port\dist\Katam-Windows.exe` | 首次运行时选择本地游戏数据 |
| `port\package_windows.bat play` | `port\dist\Katam-Play.exe` | 个人使用，包含本地校验过的游戏数据 |
| `port\build_msvc.bat build` | `port\bin\katam_port.exe` 和运行库 | 开发、调试和回归测试 |

个人构建和自动化测试需要 Python 3.9 以上，以及放在 `katam` 根目录下的 `baserom.gba`。美版原始文件为 16 MiB，SHA-1 为 `274b102b6d940f46861a92b4e65f89a51815c12c`。请勿提交或上传任何游戏数据、二进制文件、存档或构建目录。

## 操作和存档

- 方向键移动，X 跳跃，Z 攻击或吸入，A 和 S 对应 L 和 R。
- Enter 开始或暂停，Backspace 对应 Select，F11 切换全屏，Esc 退出。支持 SDL3 手柄。
- 在资源管理器中输入 `%LOCALAPPDATA%\KatamWindows` 可找到 `katam.sav` 和上一份备份 `katam.sav.bak`。迁移存档前请先关闭游戏。

## 回归测试

从 x64 开发者 PowerShell 在打过补丁的 `katam` 根目录运行。测试使用隔离存档。最后两条命令分别需要对应的本地构建产物。

```powershell
.\port\build_msvc.bat build
ctest --test-dir port\build -j 3 --output-on-failure
py -3 port\tools\test_rooms.py --full --jobs 4
py -3 port\tools\test_windows.py --exe port\dist\Katam-Windows.exe --full
py -3 port\tools\test_windows.py --exe port\dist\Katam-Play.exe --embedded --full
```

已在 Windows 11 x64 上用 MSVC 19.44 和 19.50 构建验证。依赖清单固定了 SDL3 3.4.16 的 vcpkg 基线。支持单机和电脑队友，未实现 GBA 联机线多人联网。Windows 10、ARM64 和物理手柄尚未逐一实测。批量房间测试检查稳定性，不能替代逐条路线通关。

打补丁后的 `docs/port/ARCHITECTURE.md` 说明了实现和测试边界。原版 GBA 构建请按上游 `INSTALL.md` 配置，并使用 `make compare -j6` 校验。
