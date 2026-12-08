<div align="center">
  <img src="./ICON_256.PNG" width="128" height="128" alt="FBNeo Plus Logo" />
  <h1>FBNeo Plus for 飞牛 OS (fnOS)</h1>
  <p><strong>飞牛 OS 原生多核心复古游戏中心 — 23 款内置核心开箱即玩、NAS + 电脑直读、全中文封面墙、云存档与远程联机</strong></p>

  <p>
    <a href="https://github.com/Alicace/fbneo-plus-releases/releases"><img src="https://img.shields.io/github/v/release/Alicace/fbneo-plus-releases?display_name=tag&v=1.6.5" alt="Latest release" /></a>
    <img src="https://img.shields.io/badge/fnOS-x86__64%20%7C%20ARM64-2ea44f" alt="fnOS" />
    <img src="https://img.shields.io/badge/Emulator-23%20Builtin%20%2B%2016%20Online-2563eb" alt="Cores" />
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
      <sub><b>浅色主题瞬切</b> · 零扫盘瞬时主题切换与首屏防白屏</sub>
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

## ✨ v1.6.5 新版亮点

- 🖥️ **双架构官方签名包（`x86_64` & `ARM64`）**：提供官方开发者数字签名安装包，支持系统自动识别硬件架构并检测版本更新。
- 💻 **电脑 / U 盘本地 ROM 文件夹双模式**：
  - **本地直读不上传**：直接挂载电脑或 U 盘文件夹立即游玩，不占用 NAS 空间，游戏存档与金手指仍自动保存至 NAS；游戏库卡片清晰区分 `NAS` 与 `电脑` 标签。
  - **文件夹批量上传**：支持从浏览器按文件夹一键上传整套 ROM / BIOS / 金手指入库。
- 📂 **封面与金手指独立目录归位**：
  - 「封面与图包」集成自定义预览图目录与自定义封面镜像前缀；「金手指」集成自定义金手指目录管理；「模拟器设置 → 进阶」支持配置 HTTP / SOCKS5 刮削代理。
  - 「手动选封面」支持本地图库秒搜与在线候选检索切换。
- ⚡ **大包兼容与秒开体验**：自动识别嵌套复古整合包并跳过辅助目录误扫，支持主机大体积 ROM 压缩传输与浏览器本地缓存秒开，新增低配显卡兼容模式与 8 向触屏虚拟摇杆。

---

## 📖 项目介绍

**FBNeo Plus for fnOS** 是专为 **飞牛私有云 OS (fnOS)** 打造的轻量化多核心复古游戏中心。内置 **23 款离线模拟核心**（涵盖街机、主流家用机/掌机及步步高/文曲星/J2ME），另提供 **16 款在线按需扩展核心**，无需 Docker 或复杂环境，装完即可通过桌面浏览器或飞牛手机 App 随时畅玩 NAS 或本地目录中的经典游戏。

---

## 🚀 核心功能全景

| 模块 | 核心特性说明 |
| :--- | :--- |
| **23+16 全能核心** | 离线内置 FBNeo、MAME 2003-Plus、CPS-1/2、FC/NES/FDS、SFC/SNES、MD/SMS/GG/32X、GBA/GB/GBC、PS1、NDS、N64、PCE、NGP、WS、步步高/文曲星/Java 等核心，支持单游戏一键切换核心与在线扩展核心管理。 |
| **浏览器极速缓存** | 核心与 ROM 智能本地缓存，配合压缩传输加速，局域网与外网重开均享秒级加载体验。 |
| **万款 ROM 毫秒索引** | 增量复用本地索引缓存，重启后无需全盘重扫，轻松流畅浏览 30,000+ 游戏库。 |
| **6 层全覆盖封面引擎** | 自定义预览目录 → 本地图包 → 伴生图片 → 内嵌图标 → 多镜像在线刮削 → 高质感仿真灯箱兜底，支持按游戏「手动选封面」或上传自定义图片。 |
| **多种游戏来源接入** | 支持飞牛本地目录授权、零散单文件试玩、远程 SMB / WebDAV 挂载、浏览器文件夹上传以及电脑/U盘本地直读（不上传）。 |
| **基板 BIOS 与体检** | 覆盖 29 种常见街机与主机 BIOS 状态检测与一键导入，支持红绿灯全库兼容性体检与无损移出/恢复。 |
| **ESC 暂停 & 键位速查** | 游玩中支持 10 槽位带缩略图云端存档、出招表、金手指、街机 DIP 跳线、低配显卡兼容模式与 P1~P6 键盘/手柄可视化改键。 |
| **触屏操控与自定义布局** | 原生多点触控响应，支持十字方向键 / 8 向虚拟摇杆自由切换、必杀技组合宏以及竖屏/横屏按键位置/缩放/透明度自由编辑。 |
| **低延迟远程联机** | 支持房间码开黑与远程手柄输入同步，局域网及公网均可配置专属 TURN 中继加速。 |
| **三档安全卸载 & 更新** | 卸载向导提供保留资料 / 仅清缓存 / 彻底清除应用数据三档选择（永不删除外部授权目录）；内置版本检查与在线更新提示。 |

---

## 🕹️ 主要内置模拟核心与格式

| 分类 | 核心标识 | 模拟平台 | 支持格式 |
| :--- | :--- | :--- | :--- |
| 街机 | `fbneo` | FinalBurn Neo（CPS1/2/3、NeoGeo、PGM、Cave、彩京、Konami 等） | `.zip` `.7z` `.cue` `.ccd` `.iso` |
| 街机 | `mame2003_plus` | MAME 2003-Plus（兼容经典 MAME 0.78 ROM 集） | `.zip` `.7z` `.chd` |
| 街机 | `fbalpha2012_cps1` | Capcom CPS-1 轻量专用核心 | `.zip` |
| 街机 | `fbalpha2012_cps2` | Capcom CPS-2 专用核心（支持早期 XOR 版） | `.zip` |
| 家用机 | `fceumm` | 任天堂 FC / NES / 磁碟机 FDS | `.nes` `.fds` `.unf` `.unif`（及 `.zip`） |
| 家用机 | `snes9x` | 任天堂 SFC / SNES | `.sfc` `.smc` `.fig` `.swc`（及 `.zip`） |
| 家用机 | `genesis_plus_gx` | 世嘉 MD / Genesis / Master System / Game Gear | `.md` `.gen` `.smd` `.sms` `.gg` `.sg` |
| 家用机 | `picodrive` | 世嘉 Sega 32X / Mega-CD / MD 高速核心 | `.32x` |
| 掌机 | `mgba` | 任天堂 GBA / GB / GBC | `.gba` `.gb` `.gbc` |
| 主机 | `pcsx_rearmed` | 索尼 PlayStation (PS1) | `.pbp` `.cue` `.chd` `.iso` |
| 掌机 | `melonds` | 任天堂 Nintendo DS（支持触屏直点下屏） | `.nds` |
| 主机 | `mupen64plus_next` | 任天堂 Nintendo 64 (N64) | `.z64` `.n64` `.v64` |
| 家用机 | `mednafen_pce` | NEC PC Engine / TurboGrafx-16 / SuperGrafx | `.pce` `.sgx` |
| 掌机 | `mednafen_ngp` | SNK Neo Geo Pocket / Color | `.ngp` `.ngc` |
| 掌机 | `mednafen_wswan` | 万代 WonderSwan / Color | `.ws` `.wsc` |
| 怀旧设备 | `bbk` / `j2me` / `wqx` | 步步高电子词典、Java 手机游戏、文曲星等 | `.lib` `.jar` `.lav` `.gam` `.bin` |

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
1. **应用内一键导入（推荐）**：点击侧边栏 **「BIOS 与体检」** → 选择从飞牛文件管理或本地上传导入即可自动识别。
2. **手动放入共享目录**：将 BIOS 放入应用共享目录 `fbneo-plus/bios/`，或放在已授权游戏目录下的 `bios/` 子目录。
3. **街机命名提示**：街机核心（FBNeo / MAME）按标准英文短名匹配驱动（如 `kov.zip`、`kof97.zip`、`ddsom.zip`），请勿将街机 `.zip` 改为中文文件名；若遇老版 ROM 集提示兼容问题，可切换 **MAME 2003-Plus** 核心重试。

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

- **游戏手柄**：即插即用兼容 Xbox / PlayStation / Switch Pro / 8BitDo 等标准手柄，支持摇杆死区、SOCD 清洗、连发（Turbo）与组合宏。
- **手机端触控与自定义布局**：支持十字方向键与 8 向虚拟摇杆切换，游戏内可随时调整按键位置、大小与透明度。

---

## 📦 安装、升级与卸载指南

### 1. 全新安装
1. 前往 [**Releases 页面**](https://github.com/Alicace/fbneo-plus-releases/releases/latest) 按设备架构下载对应安装包：
   - x86_64 机型：`fbneo-plus-1.6.5-linux-amd64.fpk`
   - ARM64 机型：`fbneo-plus-1.6.5-linux-arm64.fpk`
   - （可选通过同目录 `.sha256` / `SHA256SUMS` 校验文件完整性）
2. 登录飞牛 OS → 打开 **应用中心** → 点击右上角 **手动安装** → 上传 `.fpk` 安装包。
3. 安装后在应用内点击 **「添加游戏」**，可选择挂载飞牛本地目录、远程 SMB/WebDAV、或打开电脑/U盘本地文件夹直接游玩。

### 2. 覆盖升级
直接下载最新版 `.fpk` 在飞牛应用中心覆盖安装即可，系统将平滑重启服务并完整保留您的配置、存档、已刮削封面与授权目录。

### 3. 三档安全卸载
卸载向导提供保留全部资料、仅清缓存、或彻底清除应用专属目录三档策略（**通过飞牛文件管理授权接入的外部个人游戏目录永远不会被删除**）。

---

## 🔄 自动检查更新与许可说明

- 应用内置轻量版本更新检测（读取 [`version.json`](./version.json) 与 Releases 信息），打开应用即可感知新版。
- **软件许可**：本应用主体程序为私有闭源软件，仅限飞牛 fnOS 个人非商业使用，详见 [`LICENSE`](./LICENSE)。
- **第三方组件**：随附的第三方模拟运行时及开源模拟核心属于独立第三方组件，详见 [`THIRD_PARTY_LICENSES.txt`](./THIRD_PARTY_LICENSES.txt)。
