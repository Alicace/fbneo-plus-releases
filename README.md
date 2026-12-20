![100Play 全能模拟器 · 家庭游戏库](docs/100play.png)

# 100Play 全能模拟器 · 飞牛 fnOS

> **新版高级功能免费试用 1 个月。** 符合条件的账号和设备可在「高级功能」中领取。试用结束后，如需继续使用高级功能，需订阅开通。到期不自动扣费，免费功能照常使用。

**100Play（原 FBNeo Plus 复古街机模拟器）全面升级！** 从街机双打到掌机冒险，把珍藏的游戏放进 NAS，在电脑、手机和电视上玩。

**[下载 v1.6.9](https://github.com/Alicace/fbneo-plus-releases/releases/tag/v1.6.9)**　·　[高级功能](#高级功能)　·　[免费游玩](#免费游玩)　·　[第一次玩](#第一次玩)　·　[更新日志](CHANGELOG.md)

## 下载与升级

**升级会重启 100Play。请先存档，结束正在进行的游戏和投屏，再沿用原安装渠道升级，保留应用数据。**

| 飞牛设备 | 安装包 | 校验文件 |
| --- | --- | --- |
| Intel / AMD（x86_64） | [下载 amd64.fpk](https://github.com/Alicace/fbneo-plus-releases/releases/download/v1.6.9/fbneo-plus-1.6.9-linux-amd64.fpk) | [SHA-256](https://github.com/Alicace/fbneo-plus-releases/releases/download/v1.6.9/fbneo-plus-1.6.9-linux-amd64.fpk.sha256) |
| ARM64（aarch64） | [下载 arm64.fpk](https://github.com/Alicace/fbneo-plus-releases/releases/download/v1.6.9/fbneo-plus-1.6.9-linux-arm64.fpk) | [SHA-256](https://github.com/Alicace/fbneo-plus-releases/releases/download/v1.6.9/fbneo-plus-1.6.9-linux-arm64.fpk.sha256) |

安装包沿用 fbneo-plus 文件名。手动安装请在飞牛「应用中心」选择对应的 .fpk 文件。升级前请备份存档与配置。TV 助手可在应用内「TV 模式」下载。

游戏和 BIOS 需自备。部分核心需另行安装，游戏兼容性和存档支持因核心及设备而异。

## 这次更新了什么

- **授权刷新**　修复部分用户已登录飞牛，仍看不到高级功能权益和价格的问题。打开 100Play 后会在后台关联当前账号，遇到短暂网络故障会自动重试。点击「刷新授权」可重新查询权益和价格。
- **退出与切换账号**　在「玩家中心 → 概览」退出 100Play 后，可选择「普通账号登录」。退出会断开当前投屏，飞牛桌面仍保持登录。
- **独立登录**　飞牛用户可从 HTTPS 飞牛桌面进入「玩家中心 → 概览 → 本人独立登录」，单独设置 100Play 密码。在内网独立登录页输入页面显示的登录名（含开头的 @）和该密码，即可沿用原玩家档案和存档。请勿输入飞牛系统密码。
- **家庭账号**　管理员可以创建普通账号、重置密码、移除账号或恢复保留的资料。创建并启用普通账号时，应用会尝试自动开启内网登录入口。若入口未开启，请在「玩家中心 → 家庭 → 独立登录入口」检查设置。
- **分享与隐私**　可直接勾选同意协议，再点「一键开启」。协议全文仍可随时展开查看。
- **游戏兼容性**　改进 FBNeo 街机和 PS1 的 BIOS 识别，优化 PS1 多盘游戏的换盘提示。
- **故障诊断**　在「模拟器设置」中选择「导出故障诊断」，可查看网络连接、授权、游戏启动与延迟等信息。最近 30 分钟内的有限记录只保留在本机内存中，不会自动上传。

升级后请关闭旧页面，用原飞牛账号重新打开 100Play。若权益还未显示，请在「高级功能」中点一次「刷新授权」。已付费用户请勿重复付款。若问题持续，请尽快导出诊断文件，私下交给支持人员。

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
