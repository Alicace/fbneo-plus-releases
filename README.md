<p align="center">
  <img src="./ICON_256.PNG" width="96" height="96" alt="FBNeo Plus Logo" />
</p>

<h1 align="center">FBNeo Plus for 飞牛 OS (fnOS)</h1>

<p align="center">
  飞牛 OS 原生 15 核心复古游戏模拟器 — 官方安装包下载与自动更新源
</p>

<p align="center">
  <a href="https://github.com/Alicace/fbneo-plus-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/Alicace/fbneo-plus-releases?label=最新版本&color=2563eb" alt="Latest Release" />
  </a>
  <a href="https://github.com/Alicace/fbneo-plus-releases/releases/latest">
    <img src="https://img.shields.io/badge/平台-fnOS%20x86__64-0ea5e9" alt="fnOS x86_64" />
  </a>
</p>

---

## 核心亮点

- **15 核心全平台覆盖**：内置 FinalBurn Neo、MAME 2003-Plus、CPS-1/2、FC/NES/FDS、SFC/SNES、MD/SMS/GG/32X、GBA/GB/GBC、PS1、NDS、N64、PCE、NGP、WonderSwan。
- **局域网 HTTP 极速秒开**：内置三级核心缓存引擎（内存 `WebAssembly.Module` 复用 + HTTP/HTTPS 全兼容 `IndexedDB` 预解压缓存 + 空闲后台预热），跳过重复下载与 7z 解压，二次进入游戏秒级开玩。
- **万款 ROM 毫秒级索引**：持久化本地索引缓存 + `Size+ModTime` 增量复用，关闭重启零全盘重扫；支持飞牛原生文件管理多目录与单 ROM 授权。
- **6 层中文封面墙引擎**：内置全量中文游戏库、后台可暂停/断点续刮任务中心与高质感仿真卡带封面兜底。
- **29 种基板 BIOS 智能检测与一键导入**：自动检索 `fbneo-plus/bios/`、`system/fbneo/`、`BIOS/` 等常见路径，提供可视化「基板 BIOS 管理」面板支持一键导入。
- **全端优雅体验与低延迟联机**：桌面端与手机竖屏/90°旋转横屏全屏自适应、虚拟按键自由拖动/缩放编辑器、10 槽云端即时存档、金手指、MAME `command.dat` 出招表与低延迟 WebRTC DataChannel 远程联机。

---

## 下载与安装（飞牛 OS）

1. 前往 [**Releases 最新版本页面**](https://github.com/Alicace/fbneo-plus-releases/releases/latest) 下载 `fbneo-plus-1.5.6-linux-amd64.fpk`（可对照同页面 `.sha256` 校验文件完整性）。
2. 打开飞牛 OS **应用中心** → 点击右上角 **手动安装** → 选择下载好的 `.fpk` 文件完成安装。
3. 将游戏 ROM 放入飞牛文件管理器自动创建的 `fbneo-plus/roms` 目录，或在应用内点击 **「+ 添加游戏」** 直接授权 NAS 已有游戏文件夹即可开玩。

> 覆盖升级会自动平滑保留您的配置、存档与授权目录，无需卸载重装。

---

## 常见基板 BIOS 摆放指引

部分街机基板与光盘主机游戏需要对应的 BIOS 文件（本软件不包含任何受版权保护的 ROM 或 BIOS，请自行准备）：

| 基板 / 平台 | 标准文件名 | 代表游戏 |
| :--- | :--- | :--- |
| **IGS PGM 基板** | `pgm.zip` | 三国战纪 / 风云再起、西游释厄传、形意拳 |
| **SNK Neo Geo MVS** | `neogeo.zip` | 拳皇 94~2003、合金弹头 1~5/X、侍魂、饿狼传说 |
| **Capcom QSound (可选)** | `qsound.zip` | 恐龙快打、名将、龙与地下城 2、少年街霸 3 |
| **FC 磁碟机 (FDS)** | `disksys.rom` | 恶魔城 FDS、塞尔达传说磁碟版 |
| **Sony PlayStation (PS1)** | `scph5501.bin` | 恶魔城月下夜想曲、最终幻想 7~9、生化危机 |
| **NEC PC Engine CD** | `syscard3.pce` | 恶魔城 X 血之轮回、天外魔境 2 |

**摆放方式（任选其一）**：
- 在应用内点击 **「🧩 基板 BIOS 管理」**，直接从飞牛文件管理或本地浏览器一键导入；
- 或手动放入飞牛共享目录 `fbneo-plus/bios/`，亦自动兼容游戏目录下的 `bios/`、`BIOS/`、`fbneo/`、`system/`、`system/fbneo/` 子目录。

---

## 许可声明

- 本软件主体为私有闭源软件，详见 [`LICENSE`](./LICENSE)。
- 内置的第三方模拟器运行框架与 Libretro 核心遵循各自原始开源许可协议，详见 [`THIRD_PARTY_LICENSES.txt`](./THIRD_PARTY_LICENSES.txt)。
