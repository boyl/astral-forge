[![Downloads](https://img.shields.io/github/downloads/boyl/astral-forge/total?label=Downloads&color=blue)](https://github.com/boyl/astral-forge/releases) [![Stars](https://img.shields.io/github/stars/boyl/astral-forge?label=Stars)](https://github.com/boyl/astral-forge/stargazers) [![Latest Release](https://img.shields.io/github/v/release/boyl/astral-forge?label=Release)](https://github.com/boyl/astral-forge/releases/latest) [![License](https://img.shields.io/github/license/boyl/astral-forge?label=License)](https://github.com/boyl/astral-forge/blob/HEAD/LICENSE)

# Astral Forge · 星界战士 Mod 开发基座

基于原 aamod 的 MIT 源码和历史继续维护，为《星界战士》（Astral Ascent）的 C/C++ Mod 开发者提供加载器、版本化 C ABI 和游戏适配接口。

当前 **0.1.9-dev · 2026-12-14 兼容与维护工具预发布**。按可服务更多开发者的方向设计，当前以少量开发者试用标准交付。

## 目录

- [下载与兼容](#下载与兼容)
- [关键功能](#关键功能)
- [安装与卸载](#安装与卸载)
- [开始开发](#开始开发)
- [示例与文档](#示例与文档)
- [验证与限制](#验证与限制)
- [反馈与许可证](#反馈与许可证)

## 下载与兼容

前往 [2.7.6 单人兼容与维护工具预发布](https://github.com/boyl/astral-forge/releases/tag/v0.1.9-dev-20261214) 下载所需文件。

- `aamod-0.1.9-dev-runtime.zip`：加载器、预编译示例、SDK、安装器、新版诊断脚本和文档。
- `aamod-0.1.9-dev-source.zip`：可独立构建的源码与游戏更新维护工具。
- `aamod-0.1.9-dev-sha256.json`：归档与逐文件 SHA-256 清单。

已安装 2026-10-11 兼容修订的用户无需重装核心。旧包诊断脚本会将 2.7.6 误报为不支持。请从新运行包执行 `tools/diagnose.ps1`，兼容性判断见下方验收记录。

已在 **Steam Windows x64 · Astral Ascent 2.7.6 · 单人** 完成 P0 验收。预设恢复在窗口模式通过，全屏稳定性待复测。运行时按代码、字段和调用关系验证能力，哈希用于诊断和制品核对。详见 [2.7.6 验收](docs/acceptance/2.7.6兼容性.md)、[2.7.3 历史验收](docs/acceptance/更新兼容性.md) 和 [试用验收矩阵](docs/试用验收矩阵.md)。

## 关键功能

| 能力 | 可以构建的内容 |
| --- | --- |
| 加载与 SDK | C/C++ 原生插件、日志、配置、锚点与 hook；ABI 1，API 328 字节，保留旧前缀 |
| 状态与原生事件 | 场景、玩家、血量、法力；响应原生伤害、水晶拾取、开局和结束 |
| 构筑接口 | 光环/技能目录、五个光环槽与四个技能槽，按契约受控修改 |
| 受控命令 | 回血、法力补充、装备修改、原生保存派发和请求结果 |
| 菜单与持久数据 | 共享搜索选配菜单、键鼠交互、插件自有预设和跨进程恢复 |
| 图片服务 | 插件 PNG 服务、原生图片替换/恢复；任意新资源注册尚未开放 |

`build_selector` 演示选配与预设；`event_responder` 演示伤害回血和水晶拾取补充法力。玩法修改示例默认关闭，需要明确启用。

## 安装与卸载

支持两种方式：**手动复制安装**或**PowerShell 自动化脚本安装**。两者使用相同的运行包和默认 winmm 入口；Steam 工坊订阅只负责下载，不会代替这两种安装步骤。

### 方式一：手动复制安装（不运行安装脚本）

关闭游戏，解压运行包。通过 Steam「属性 → 已安装文件 → 浏览」打开包含 `Astral Ascent.exe` 的游戏目录。

| 来源 | 复制到游戏目录后的名称 |
| --- | --- |
| 运行包 `out/winmm.dll` | `winmm.dll` |
| 运行包 `out/aamod_core.dll` | `aamod_core.dll` |
| 本机 Windows 的 `%WINDIR%\System32\winmm.dll` | **`winmmHooked.dll`** |

第三项必须使用本机 **System32 的 64 位系统 DLL**，复制后重命名；不能用 `SysWOW64` 的 32 位版本。运行包不分发微软系统 DLL。

如果游戏目录已存在上述任一目标文件，先确认来源和原有安装方式，不直接覆盖。脚本安装的旧版本先用脚本卸载；其他 Mod 的同名入口需要先处理兼容。保留 BD 的 `version.dll`，不要把包内 `d3d11.dll` 一并复制进去。

安装自己的插件时，把 DLL、`mod.json` 和所需 `assets` 放到 `aamod/mods/<插件目录>`。默认数据目录的配置和日志会在首次启动时创建；框架安装本身不会启用全部示例。可从 Steam 正常启动游戏，检查 `aamod/logs/aamod.log` 是否记录核心就绪；玩法修改或原生事件仍需显式启用对应开关。

手动安装不会生成脚本的 `aamod/install.json`，因此不能直接使用脚本卸载或覆盖更新。完整目录示意、示例启用、手动卸载和切换方式见 [手动安装说明](docs/手动安装.md)。

### 方式二：PowerShell 自动化脚本安装（推荐）

需要 PowerShell 7。脚本自动复制文件、校验哈希、记录安装清单，并为更新/卸载提供回滚保护。解压运行包，关闭游戏，在解压目录执行：

```powershell
./install.ps1 -GameDir '你的 Astral Ascent 游戏目录' -WhatIf
./install.ps1 -GameDir '你的 Astral Ascent 游戏目录'
./tools/launch-game.ps1 -GameDir '你的 Astral Ascent 游戏目录'
```

默认使用 **winmm 入口**，保留 BD Mod 的 `version.dll`；未知入口和文件漂移拒绝覆盖。安装、更新与卸载保留用户插件、配置和日志；游戏目录需要写权限。

受控命令用启动脚本 `-Commands` 显式启用。原生事件与插件启用方式见 [内容开发者快速开始](docs/内容开发者快速开始.md)。渲染回调默认关闭，需要 `-Render` 显式开启；当前推荐默认 winmm 路径。

```powershell
./tools/launch-game.ps1 -GameDir '你的 Astral Ascent 游戏目录' -Commands
./install.ps1 -GameDir '你的 Astral Ascent 游戏目录' -Uninstall
```

更换入口前先卸载。完整安装和排错见 [试用版交付流程](docs/试用版交付流程.md) 与 [SUPPORT](SUPPORT.md)。

## 开始开发

构建需要 Windows x64、PowerShell 7、Visual Studio C++ 构建工具和 Python 3.11 以上。源码包或仓库均可独立构建，命令在 PowerShell 7 中执行：

```powershell
./build.ps1 -Test -PythonPath '你的 Python 可执行文件路径'
./tests/run-contracts.ps1
./tests/run-installer.ps1
./tools/build-mod.ps1 -ModDirectory ./mods/template
```

从 `mods/template` 开始，按结构大小与能力检查访问 API。先在独立宿主验证，再部署到匹配版本游戏。插件是原生 DLL，没有恶意代码沙箱；仅加载可信插件。

## 示例与文档

运行包包含 14 个示例及其源码，公开示例只依赖 SDK。

- [内容开发者快速开始](docs/内容开发者快速开始.md)：两个完整示例、启用步骤与开发闭环。
- [开发者起步](docs/开发者起步.md) · [SDK 稳定规则](docs/SDK稳定规则.md)。
- [只读状态](docs/只读状态接口.md) · [状态事件](docs/状态事件接口.md) · [原生玩法事件](docs/原生玩法事件接口.md)。
- [受控修改](docs/受控修改接口.md) · [PNG 服务](docs/PNG资源接口.md) · [原生图片替换](docs/原生图片替换接口.md)。
- [内容开发闭环](docs/内容开发闭环.md) · [路线图](docs/接管与路线图.md) · [CHANGELOG](CHANGELOG.md)。

## 验证与限制

后续游戏更新的维护入口见 [游戏更新维护](docs/游戏更新维护.md)：只读契约扫描、跨轮次比较、隔离验收清单、存档保护与证据关联。工具随源码提供，不以版本号或整文件哈希限制能力，也不会把离线定位成功自动标成实机通过。

试用候选通过独立解压构建、14 示例编译、旧 ABI/宿主契约、安装/诊断/卸载与包审计。技能名称、图标、施法、升级尾部、换房和重启有隔离实机证据；双示例同进程组合及组合预设新进程恢复通过。部分历史结束事件证据对应此前构建，以验收矩阵为准。

- 仅认证上述精确版本与单人；多人、控制器、其他 DPI 和其他版本未认证。
- 技能替换清除四个 gambit ID，保留升级及实例身份尾部；不提供任意等级或冷却写入。
- `SAVE_DISPATCHED` 只表示原生保存入口已派发，不代表持久化成功。
- Lua、通用房间事件、其他拾取类型、任意新资源注册与热重载尚未开放。
- 曾发生 D3D 设备失效，后续台前启动未复现，根因未确定；后台独立桌面路线不作为支持能力。图形设备重建未认证。

## 反馈与许可证

问题提交到 [Issues](https://github.com/boyl/astral-forge/issues)，附游戏/框架版本、日志与复现步骤，先删除个人信息。贡献见 [CONTRIBUTING](CONTRIBUTING.md)。

保留原 aamod 的 MIT 许可与贡献者声明，见 [LICENSE](LICENSE)；依赖见 [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES.md)。社区项目，与游戏官方没有隶属关系，不分发游戏资源、个人存档或 BD Mod。
