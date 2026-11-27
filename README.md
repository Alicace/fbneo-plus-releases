<div align="center">
  <img src="./ICON_256.PNG" width="128" height="128" alt="FBNeo Plus Logo" />
  <h1>FBNeo Plus for 飞牛 OS (fnOS)</h1>
  <p><strong>飞牛 OS 原生 15 核心复古游戏模拟器 — 局域网零延迟秒开、全量中文封面墙、全端自适应与远程联机</strong></p>

  <p>
    <a href="https://github.com/Alicace/fbneo-plus-releases/releases"><img src="https://img.shields.io/github/v/release/Alicace/fbneo-plus-releases?display_name=tag" alt="Latest release" /></a>
    <a href="https://github.com/Alicace/fbneo-plus-releases/releases"><img src="https://img.shields.io/github/downloads/Alicace/fbneo-plus-releases/total" alt="Downloads" /></a>
    <img src="https://img.shields.io/badge/fnOS-x86__64-2ea44f" alt="fnOS" />
    <img src="https://img.shields.io/badge/Emulator-15%20Cores%20Built--in-2563eb" alt="Cores" />
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-Proprietary-red.svg" alt="License" /></a>
  </p>

  <p>
    <a href="https://github.com/Alicace/fbneo-plus-releases/releases/latest"><strong>下载最新版本 (.fpk)</strong></a> ·
    <a href="#-产品截图">产品截图</a> ·
    <a href="CHANGELOG.md">查看更新日志</a> ·
    <a href="#-基板-bios-配置指南">基板 BIOS 配置</a> ·
    <a href="#-默认操作与快捷键">操作与快捷键</a> ·
    <a href="https://github.com/Alicace/fbneo-plus-releases/issues">问题反馈</a>
  </p>
</div>

---

## 📸 产品截图

### 网页端 / 飞牛桌面端

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./docs/screenshots/web-01-library-dark.png" alt="桌面深色游戏库封面墙" width="100%" /><br />
      <sub><b>深色游戏库封面墙</b> · 万款 ROM 毫秒级索引与 6 层中文封面引擎</sub>
    </td>
    <td align="center" width="50%">
      <img src="./docs/screenshots/web-02-library-light.png" alt="桌面浅色游戏库封面墙" width="100%" /><br />
      <sub><b>浅色主题瞬切</b> · 零扫盘 0ms 主题切换与首屏防白屏</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./docs/screenshots/web-03-gameplay.png" alt="桌面端龙与地下城2实机游玩" width="100%" /><br />
      <sub><b>桌面实机游玩</b> · 龙与地下城 2 暗黑秘影 60FPS 流畅运行</sub>
    </td>
    <td align="center" width="50%">
      <img src="./docs/screenshots/web-04-pause-keyguide.png" alt="ESC暂停菜单与可视化键位对照" width="100%" /><br />
      <sub><b>ESC 暂停与键位速查</b> · 即时存档、出招表、金手指与可视化键位</sub>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <img src="./docs/screenshots/web-05-bios-manager.png" alt="基板 BIOS 状态检测与一键导入管理" width="76%" /><br />
      <sub><b>基板 BIOS 管理面板</b> · 29 种街机/家用机基板自动识别、状态检测与飞牛文件管理一键导入</sub>
    </td>
  </tr>
</table>

### 手机移动端（飞牛 App / 移动浏览器全端适配）

<p align="center">
  <img src="./docs/screenshots/mobile-01-library.png" width="23%" alt="手机竖屏游戏库" />
  <img src="./docs/screenshots/mobile-02-gameplay-portrait.png" width="23%" alt="手机竖屏实机游玩" />
  <img src="./docs/screenshots/mobile-03-gameplay-landscape.png" width="23%" alt="手机横屏全屏影院" />
  <img src="./docs/screenshots/mobile-04-touch-editor.png" width="23%" alt="手机虚拟按键自由编辑模式" />
</p>
<p align="center">
  <sub>从左至右：<b>竖屏双列封面库</b> · <b>竖屏大号虚拟按键实机</b> · <b>90° 横屏全屏影院模式</b> · <b>虚拟按键自由拖动 / 缩放编辑模式</b></sub>
</p>

---

## ✨ v1.5.7 新版亮点

- ⚙️ **全新「核心管理」中心 & 在线扩展核心下载**：内置 15 核心外新增 14 款官方在线扩展核心（`MAME 2003`、`Nestopia`、`Gambatte`、`DeSmuME`、`ParaLLEl N64`、`Yabause` 等）一键下载至 `share/cores/` 持久保存，并支持本地上传或从飞牛 NAS 手动导入自定义核心；严格执行 **核心 ID + SHA-256 双重去重拦截（HTTP 409）** 与内置核心卸载保护。
- 🧪 **全库万款 ROM 兼容性并发体检 & 一键修复**：内置多线程体检引擎，秒级排查全库街机与家用机 ROM 的缺失 BIOS、缺失父包、压缩包异常及不兼容 FBNeo 的 ROM，并支持「⚡ 一键批量切换推荐核心」（如自动切至 `MAME 2003-Plus`）后自动复检归零。
- 🧩 **基板 BIOS 管理再升级**：状态文案全面去歧义（`✅ 已就绪` / `❌ 缺失（必需）` / `⚪ 未安装（按需）`），新增「🔍 扫描 NAS 补全」自动归集各目录散落 BIOS 至 `share/bios/`，支持「⚡ 一键刮削缺失 BIOS」（内置开源清洁室 BIOS 及自定义镜像源），并修复街机 `biosUrl` 补齐 `.zip` 后缀。
- ⚡ **局域网 HTTP 极速秒开引擎**：攻克非 HTTPS 局域网无 CacheStorage 痛点，**L1 内存 `WebAssembly.Module` + L2 `IndexedDB` 预解压 + L3 空闲预热** 三级引擎彻底跳过重复下载与 7z 解压；升级飞牛应用中心链接式 `manifest` 与设置页推荐生态。
- 🎛️ **移动端虚拟按键自由编辑 & 全端适配**：支持竖屏/横屏独立拖动定位、拖拽缩放与透明度调节；顶栏版本徽章自动感知 GitHub 新版并一键直达更新。

---

## 📖 项目介绍

**FBNeo Plus for fnOS** 是专为 **飞牛私有云 OS (fnOS)** 深度打造的原生轻量化多核心复古游戏中心。所有 15 个模拟器 WASM 核心均内置在离线安装包中，无需 Docker、无需配置复杂环境，装完即可通过电脑浏览器或飞牛手机 App 随时畅玩 NAS 中珍藏的街机与经典家用机 / 掌机 ROM。

---

## 🚀 核心功能全景

| 模块 | 核心特性说明 |
| :--- | :--- |
| **15 大内置核心** | 离线打包 FBNeo、MAME 2003-Plus、CPS-1/2、FC/NES/FDS、SFC/SNES、MD/SMS/GG/32X、GBA/GB/GBC、PS1、NDS、N64、PCE、NGP、WS，按文件头与扩展名自动匹配核心，支持单游戏一键切换核心。 |
| **HTTP 预解压秒开** | 三级核心缓存（内存 `WebAssembly.Module` + 全协议 `IndexedDB` 预解压持久化 + 空闲预热）+ 服务端 `romset-cache` 与 `immutable` 缓存头，局域网与外网均享秒级开玩。 |
| **万款 ROM 毫秒索引** | 持久化 `rom-index.json` 索引缓存 + `Size+ModTime` 增量复用，关闭重开与重启服务零全盘重扫；事件驱动长效列表缓存，10,000+ ROM 秒级加载。 |
| **6 层全覆盖封面引擎** | 本地预览目录 → ZIP 图包 → ROM 同级/子目录伴生图 → ROM 内嵌图标（NDS 32×32 图标 / PS1 PBP 封面）→ 多镜像在线刮削（中文名智能映射 No-Intro）→ 高质感仿真卡带 / 灯箱 SVG 兜底。 |
| **飞牛原生文件授权** | 深度集成飞牛原生文件管理 SDK，支持多目录授权、单 ROM 文件添加、文件管理器右键「使用 FBNeo Plus 运行」以及严格路径沙箱保护。 |
| **基板 BIOS 智能管理** | 覆盖 29 种街机与主流光盘主机 BIOS 状态检测，兼容 RetroArch `system/fbneo/` 等多子目录自动发现，支持飞牛文件管理与浏览器一键导入。 |
| **ESC 暂停 & 键位速查** | 游玩中按 `ESC` 或点击菜单即刻暂停并静音，一站式提供 10 槽带缩略图云端即时存档、MAME `command.dat` 出招表、金手指、街机主板跳线 (DIP) 与 P1~P6 键盘/手柄可视化改键。 |
| **虚拟按键自由编辑** | 原生 `touchstart/move/end` 零延迟多指搓招（支持 A+B 复合键与滑指连按），竖屏/横屏独立自由拖动定位、拖拽缩放与透明度调节。 |
| **全屏 & 横竖屏影院** | 手机竖屏一键顺时针 90° 旋转进入横屏全屏影院模式（自动适配刘海安全区与方向键坐标逆变换），桌面端支持全屏与独立窗口游玩。 |
| **低延迟 WebRTC 联机** | 内置 WebSocket 房间信令 + WebRTC 视频流与无序零重传 `RTCDataChannel` 远程手柄输入，支持好友开黑与本地多手柄 6 人同屏。 |
| **后台任务中心** | 统一管理 ROM 目录异步扫描与封面后台刮削任务，支持刮削**暂停 / 继续 / 停止后断点续刮 / 彻底关闭横幅不反弹**，进游戏自动让路暂停、退游戏自动恢复。 |
| **三档安全卸载 & 更新** | 卸载弹窗提供「保留全部资料 / 仅清缓存保留 ROM 与存档 / 彻底清除专属目录」三档选择（永不删除外部授权目录）；内置 GitHub Release 自动检测更新。 |

---

## 🕹️ 支持的 15 大模拟器核心与格式

| 分类 | 核心标识 | 模拟平台 | 支持格式 |
| :--- | :--- | :--- | :--- |
| 街机 | `fbneo` | FinalBurn Neo（CPS1/2/3、NeoGeo、PGM、Cave、彩京、Konami 等） | `.zip` `.7z` `.cue` `.ccd` `.iso` |
| 街机 | `mame2003_plus` | MAME 2003-Plus（兼容经典 MAME 0.78 ROM 集） | `.zip` `.7z` `.chd` |
| 街机 | `fbalpha2012_cps1` | Capcom CPS-1 轻量专用核心 | `.zip` |
| 街机 | `fbalpha2012_cps2` | Capcom CPS-2 专用核心（支持早期 XOR 版） | `.zip` |
| 家用机 | `fceumm` | 任天堂 FC / NES / 磁碟机 FDS | `.nes` `.fds` `.unf` `.unif`（及 `.zip` 封装） |
| 家用机 | `snes9x` | 任天堂 SFC / SNES | `.sfc` `.smc` `.fig` `.swc`（及 `.zip` 封装） |
| 家用机 | `genesis_plus_gx` | 世嘉 MD / Genesis / Master System / Game Gear | `.md` `.gen` `.smd` `.sms` `.gg` `.sg` |
| 家用机 | `picodrive` | 世嘉 Sega 32X / Mega-CD / MD 高速核心 | `.32x` |
| 掌机 | `mgba` | 任天堂 GBA / GB / GBC | `.gba` `.gb` `.gbc` |
| 主机 | `pcsx_rearmed` | 索尼 PlayStation (PS1) | `.pbp` `.cue` `.chd` `.iso` |
| 掌机 | `melonds` | 任天堂 Nintendo DS（支持触屏直点下屏） | `.nds` |
| 主机 | `mupen64plus_next` | 任天堂 Nintendo 64 (N64) | `.z64` `.n64` `.v64` |
| 家用机 | `mednafen_pce` | NEC PC Engine / TurboGrafx-16 / SuperGrafx | `.pce` `.sgx` |
| 掌机 | `mednafen_ngp` | SNK Neo Geo Pocket / Color | `.ngp` `.ngc` |
| 掌机 | `mednafen_wswan` | 万代 WonderSwan / Color | `.ws` `.wsc` |

---

## 🧩 基板 BIOS 配置指南

> **合规声明**：本软件不包含、亦不分发任何受版权保护的游戏 ROM 或基板 BIOS 固件，请用户自行准备合法持有的固件文件。

| 基板 / 平台 | 标准文件名 | 代表游戏 | 必需性 |
| :--- | :--- | :--- | :---: |
| **IGS PGM 基板** | `pgm.zip` | 三国战纪 / 风云再起、西游释厄传、形意拳、怒首领蜂大往生 | 必选 |
| **SNK Neo Geo MVS** | `neogeo.zip` | 拳皇 94~2003、合金弹头 1~5/X、侍魂、饿狼传说、2020年超级棒球 | 必选 |
| **Capcom QSound** | `qsound.zip` | 恐龙快打、名将、龙与地下城 2、少年街霸 3 | 推荐 |
| **Super Kaneko Nova** | `skns.zip` | Cyvern 翼龙战机、怒火战机 | 按需 |
| **Taito C-Chip / DECO / PlayChoice-10 / Bubble** | `cchip.zip` / `decocass.zip` / `playch10.zip` / `bubsys.zip` | 彩虹岛 Extra、汉堡时间磁带版、街机马里奥等 | 按需 |
| **FC 磁碟机 (FDS)** | `disksys.rom` | 恶魔城 FDS、塞尔达传说磁碟版 | 运行 `.fds` 必选 |
| **Sony PlayStation (PS1)** | `scph5501.bin`（兼容 `scph1001/7001/5500/5502.bin`） | 恶魔城月下夜想曲、最终幻想 7~9、生化危机 | 推荐 |
| **NEC PC Engine CD** | `syscard3.pce`（兼容 `syscard2/1.pce`） | 恶魔城 X 血之轮回、天外魔境 2 | 运行 PCE-CD 必选 |
| **Sega Mega-CD / GBA** | `bios_CD_U.bin` / `gba_bios.bin` | 索尼克 CD、银河之星 / GBA 开机动画 | 按需 |

**导入与摆放方式（任选其一）**：
1. **应用内一键导入（推荐）**：点击侧边栏或工具栏 **「🧩 基板 BIOS 管理」** → 选择 **「📁 从飞牛文件管理导入」** 或 **「⬆️ 本地浏览器上传」**，导入后自动复制到 `fbneo-plus/bios/`（绝不删改外部原文件）并即时生效。
2. **手动放入共享目录**：将 BIOS 放入飞牛文件管理器的 `fbneo-plus/bios/` 目录；本应用同时自动兼容每个已授权游戏目录下的 `bios/`、`BIOS/`、`fbneo/`、`system/`、`system/fbneo/` 子目录。
3. **街机命名提示**：街机核心（FBNeo / MAME）按标准英文短名匹配驱动（如 `kov.zip`、`kof97.zip`、`ddsom.zip`），请勿将街机 `.zip` 改为中文文件名；若遇老版 MAME 0.78 合集报 `Romset is unknown`，可直接在右侧面板或诊断提示条一键切换 **MAME 2003-Plus** 核心重试。

---

## ⌨️ 默认操作与快捷键

### 桌面端默认键盘映射（P1，支持在「键位 / 手柄」弹窗完全自定义 P1~P6）

| 功能 | 默认按键 | 功能 | 默认按键 |
| :--- | :--- | :--- | :--- |
| 方向 上 / 下 / 左 / 右 | `W` / `S` / `A` / `D` | 动作键 A / B / C | `J` / `K` / `U` |
| 投币 (Coin / Select) | `5` | 动作键 D / E / F | `I` / `O` / `L` |
| 开始 (Start) | `1` | 肩键 L2 / R2 | `Q` / `E` |
| 一键爆气宏 (A+B+C) | `H` | 一键保命闪避宏 (A+B) | `Space` |
| **呼出 / 关闭暂停菜单** | **`ESC`** | **快速存档 / 读档** | 暂停菜单或顶栏存档按钮 |

- **游戏手柄**：即插即用兼容 Xbox / PlayStation / Switch Pro / 8BitDo 等标准 HTML5 Gamepad，支持摇杆死区、SOCD 格斗清洗模式、连发（Turbo）与一键组合宏。
- **手机端触控与自定义布局**：原生多点触控零延迟响应，支持双指复合键与滑指搓招；游戏内点击悬浮胶囊 **「🎛️ 调键」** 或暂停菜单 **「编辑虚拟按键」** 即可自由拖动按键位置、缩放大小与调节透明度。

---

## 📦 安装、升级与卸载指南

### 1. 全新安装
1. 前往 [**Releases 页面**](https://github.com/Alicace/fbneo-plus-releases/releases/latest) 下载最新版 `fbneo-plus-1.5.7-linux-amd64.fpk`（支持通过同目录 `.sha256` 校验文件完整性）。
2. 登录飞牛 OS → 打开 **应用中心** → 点击右上角 **手动安装** → 上传 `.fpk` 安装包。
3. 安装后自动创建共享目录 `fbneo-plus/`（含 `roms`、`bios`、`saves`、`ips`、`previews`、`dats`），可直接拷贝 ROM 或在应用内点击 **「+ 添加游戏」** 授权 NAS 已有目录。

### 2. 覆盖升级
直接下载新版 `.fpk` 在飞牛应用中心覆盖安装即可，系统将自动平滑重启后台服务并完整保留您的配置、存档、已刮削封面与授权目录。

### 3. 三档安全卸载
在飞牛应用中心卸载本应用时，卸载向导提供三档安全策略（**您通过飞牛文件管理授权接入的外部个人游戏目录永远不会被删除**）：
- **保留存档、配置与游戏资料（推荐）**：重装后自动恢复全部数据。
- **仅清理配置与封面缓存**：清理应用配置与已刮削缩略图，保留 `roms/`、`bios/` 与 `saves/` 存档。
- **彻底删除应用数据及 `fbneo-plus` 共享目录**：完全清除应用专属数据目录。

---

## 🔄 自动检查更新与许可说明

- 应用内置轻量更新源检测（自动优先读取 jsDelivr CDN 与 GitHub Raw [`version.json`](./version.json)，并回退至 GitHub Releases API），打开应用即可感知新版并在设置 → **「版本更新 & GitHub」** 中一键查看更新日志与下载最新 `.fpk`。
- **软件许可**：本应用主体程序为私有闭源软件，仅限飞牛 fnOS 个人非商业使用，详见 [`LICENSE`](./LICENSE)。
- **第三方组件**：安装包内 `app/web/ejs/` 下的 EmulatorJS 运行框架及 15 个 Libretro WASM 核心属于独立第三方开源组件，详见 [`THIRD_PARTY_LICENSES.txt`](./THIRD_PARTY_LICENSES.txt)。
