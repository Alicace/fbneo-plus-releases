![100Play 全能模拟器 · 家庭游戏库](docs/100play.png)

# 100Play 全能模拟器 · 飞牛 fnOS

> **新版高级功能免费试用 1 个月。** 符合条件的账号和设备可在「高级功能」中领取。试用结束后，如需继续使用高级功能，需订阅开通。到期不自动扣费，免费功能照常使用。

**100Play（原 FBNeo Plus 复古街机模拟器）全面升级！** 从街机双打到掌机冒险，把珍藏的游戏放进 NAS，在电脑、手机和电视上玩。

**[下载 v1.6.14](https://github.com/Alicace/fbneo-plus-releases/releases/tag/v1.6.14)**　·　[高级功能](#高级功能)　·　[免费游玩](#免费游玩)　·　[第一次玩](#第一次玩)　·　[更新日志](CHANGELOG.md)

## 下载与升级

**升级会重启 100Play。请先存档，结束正在进行的游戏和投屏，再沿用原安装渠道升级，保留应用数据。**

| 飞牛设备 | 安装包 | 校验文件 |
| --- | --- | --- |
| Intel / AMD（x86_64） | [下载 amd64.fpk](https://github.com/Alicace/fbneo-plus-releases/releases/download/v1.6.14/fbneo-plus-1.6.14-linux-amd64.fpk) | [SHA-256](https://github.com/Alicace/fbneo-plus-releases/releases/download/v1.6.14/fbneo-plus-1.6.14-linux-amd64.fpk.sha256) |
| ARM64（aarch64） | [下载 arm64.fpk](https://github.com/Alicace/fbneo-plus-releases/releases/download/v1.6.14/fbneo-plus-1.6.14-linux-arm64.fpk) | [SHA-256](https://github.com/Alicace/fbneo-plus-releases/releases/download/v1.6.14/fbneo-plus-1.6.14-linux-arm64.fpk.sha256) |

安装包沿用 fbneo-plus 文件名。手动安装请在飞牛「应用中心」选择对应的 .fpk 文件。升级前请备份存档与配置。TV 助手可在应用内「TV 模式」下载。

游戏和 BIOS 需自备。部分核心需另行安装，游戏兼容性和存档支持因核心及设备而异。

## 这次更新了什么

- **在线核心**　20 个浏览器核心优先使用国内镜像，下载慢时自动换源。FBNeo 支持分段重试，下载时可查看进度和校验状态。
- **全屏游玩**　PSP 和其他使用 NAS 本页运行的游戏可以点「隐藏」收起状态栏和操作按钮，点「菜单」重新展开。小按钮随操作栏位置吸附到屏幕角落，优先使用画面黑边，空间不足时等比调整画面。虚拟按键仍可单独开关。暂停、连接中断或需要确认结束时，会显示相应操作。
- **浏览器、H5 与视觉小说**　普通游戏窗口和 H5 游戏也能一键收起工具栏。ONS、吉里吉里2 的「菜单」入口更易点按，收起后按回车可以继续游戏。手机原有的防误触锁定仍可使用。
- **游戏库**　「一键去重」会把同一游戏的多个版本折叠到一张卡片。点「查看全部版本」可选其他版本，原文件和每个版本的存档都会保留。
- **街机与 PSP**　改进街机核心选择、父包和 BIOS 提示。NAS 支持运行《电子基盘》原版和配牌版，可读取三片文件或 ZIP。PSP 会按设备条件选择浏览器或 NAS 本页运行。本页游玩和电视投屏分别检查运行条件。
- **核心与存档**　管理员可在「核心管理 → 视觉小说」按需安装 ONS 和吉里吉里2 的配套组件。改进私人存档恢复、手机横屏和触控操作。FBNeo 浏览器核心仍通过在线安装获取。
- **账户与维护**　改进弱网下的授权查询、套餐显示和家庭账号权限。支持导出加密诊断文件，并为应用更新增加签名校验。

## 高级功能

| 功能 | 可以怎么玩 |
| --- | --- |
| **DOS · js-dos** | 打开兼容的 DOS 游戏包，用键盘和鼠标重温经典电脑游戏。 |
| **Flash · Ruffle** | 在浏览器中直接运行兼容的 SWF 小游戏。 |
| **H5** | 添加完整的网页游戏文件夹，从游戏库启动，保留原有素材和目录结构。 |
| **PSP · PPSSPP** | 支持兼容的 ISO / CSO 镜像。属于实验功能，需管理员启用，性能取决于设备与浏览器。 |
| **ONS** | 导入完整的 ONS 游戏目录，体验文字、立绘和配乐。管理员可在「核心管理」安装运行组件。 |
| **吉里吉里2 · KiriKiri2** | 运行兼容的剧情游戏。内置基础引擎，部分游戏或手机环境需另装扩展组件。 |
| **TV 模式** | 在安卓电视或平板安装 100Play TV 助手。配对后，可从电视游戏库直接玩，也可让 NAS 运行游戏、把画面和声音投到大屏，用手机当手柄。 |

## 免费游玩

浏览器端提供 **38 个免费模拟核心与游戏引擎**，其中 17 个内置，21 个可在「核心管理」按需安装。部分平台有多个兼容核心可选。

| 平台 | 支持的机型与核心 |
| --- | --- |
| 街机 | FBNeo、MAME 2003、MAME 2003-Plus、FBAlpha 2012 CPS1、FBAlpha 2012 CPS2 |
| 红白机与超任 | FC / NES、FDS（FCEUmm、Nestopia UE），SFC / SNES（Snes9x） |
| 任天堂主机 | N64（Mupen64Plus-Next、ParaLLEl N64）、Virtual Boy（Beetle VB） |
| 世嘉 | SG-1000、Master System、Game Gear、MD、Mega-CD（Genesis Plus GX），32X（PicoDrive），土星（Yabause） |
| 索尼与 NEC | PS1（PCSX ReARMed）、PCE / PCE CD（Beetle PCE） |
| 雅达利 | 2600（Stella 2014）、5200（a5200）、7800（ProSystem）、Jaguar（Virtual Jaguar）、Lynx（Handy） |
| 任天堂掌机 | GB / GBC（Gambatte）、GBA（mGBA）、NDS（melonDS、DeSmuME 2015） |
| 其他掌机 | NGP / NGPC（Beetle NeoPop）、WS / WSC（Beetle WonderSwan） |
| 主机与家用电脑 | ColecoVision（Gearcoleco）、Commodore 64（VICE x64sc）、ZX Spectrum（Fuse） |
| 电子词典 | 步步高伏魔记、三国霸业、GAM4988，文曲星 NC1020、NC2000、LavaX、GVBASIC |
| 经典手机 | 诺基亚等老手机上的 Java 游戏（J2ME） |

## 第一次玩

1. **添加游戏**　选择「添加游戏」，授权已有的飞牛游戏目录。也可用支持的电脑浏览器打开本地或 U 盘文件夹，直接读取游戏。
2. **检查核心**　保留原来的 FC、GBA 等分类目录。遇到缺少核心或固件的提示，打开「核心管理」和「BIOS 与体检」查看对应项目。
3. **选好画面显示在哪**　点「在手机玩」或在电脑浏览器启动，游戏会在当前设备运行。选「NAS 运行」时，计算交给 NAS，画面仍在当前手机或电脑显示。
4. **切到电视**　在「TV 模式」下载 TV 助手，在大屏打开后核对指纹并配对。要投屏，请在游戏详情中选电视。想直接在大屏选游戏，打开 TV 助手的游戏库即可。

<details>
<summary><strong>街机怎么投币？怎样调整按键？</strong></summary>

默认 1P 使用 WASD 移动，按 5 投币、1 开始，J / K / U / I / O / L 对应 A 到 F，Esc 打开暂停菜单。不同平台以游戏内提示为准。手机可以在「键位 / 手柄」调整触屏按键位置、大小和透明度。

</details>

<details>
<summary><strong>游戏缺少 BIOS 或启动失败怎么办？</strong></summary>

先在「BIOS 与体检」检查所选核心的要求，按提示导入自己合法持有的固件。常见文件包括 Neo Geo 的 neogeo.zip、PGM 的 pgm.zip、FDS 的 disksys.rom 和 PCE CD 的 syscard3.pce。街机压缩包请保留原英文短名，部分版本还需要匹配的父包。

</details>

<details>
<summary><strong>老用户怎样升级？</strong></summary>

请先备份存档与配置，沿用原安装渠道升级。安装包沿用 fbneo-plus 文件名，旧版自动检查更新地址保持不变。若飞牛提示版本相同或安装来源不一致，请先核对来源和版本，避免误选彻底清除数据。

</details>

## 反馈与许可

[反馈问题](https://github.com/Alicace/fbneo-plus-releases/issues) 时请附上设备架构、应用版本、核心名称和复现步骤。截图请遮挡账号、地址、配对码及个人目录。请勿上传游戏、BIOS 或存档。

本仓库提供正式安装包、校验文件和使用说明。应用主体为闭源软件。第三方组件遵循各自许可，详见 [软件许可](LICENSE) 和 [第三方许可声明](THIRD_PARTY_LICENSES.txt)。

[更新日志](CHANGELOG.md) · [版本信息](version.json) · [校验值](SHA256SUMS)
