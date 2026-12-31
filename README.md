![100Play 全能模拟器 · 家庭游戏库](docs/100play.png)

# 100Play 全能模拟器 · 飞牛 fnOS 与 Docker

**[下载 v1.7.0](https://github.com/Alicace/fbneo-plus-releases/releases/tag/v1.7.0)** · [Docker 安装](#docker-安装) · [电视与投影](#电视与投影) · [第一次玩](#第一次玩) · [更新日志](CHANGELOG.md)

把自己的游戏放进 NAS，在电脑、手机或大屏上玩。100Play 原名 FBNeo Plus，飞牛安装包仍沿用 `fbneo-plus` 文件名。

**飞牛版新增 HDMI 直投和 TV 助手免 PIN 重连。Docker 版支持独立账号、个人存档和本地同屏。**

## 下载与升级

| 在哪里用 | 下载 | 校验 |
| --- | --- | --- |
| 飞牛 · Intel / AMD | [amd64 FPK](https://github.com/Alicace/fbneo-plus-releases/releases/download/v1.7.0/fbneo-plus-1.7.0-linux-amd64.fpk) | [SHA-256](https://raw.githubusercontent.com/Alicace/fbneo-plus-releases/v1.7.0/fbneo-plus-1.7.0-linux-amd64.fpk.sha256) |
| 飞牛 · ARM64 | [arm64 FPK](https://github.com/Alicace/fbneo-plus-releases/releases/download/v1.7.0/fbneo-plus-1.7.0-linux-arm64.fpk) | [SHA-256](https://raw.githubusercontent.com/Alicace/fbneo-plus-releases/v1.7.0/fbneo-plus-1.7.0-linux-arm64.fpk.sha256) |
| Android 电视 / 投影仪 | [TV 助手 APK · 1060726](https://github.com/Alicace/fbneo-plus-releases/releases/download/v1.7.0/100Play-TV-1.6.7-1060726.apk) | [SHA-256](https://raw.githubusercontent.com/Alicace/fbneo-plus-releases/v1.7.0/SHA256SUMS) |
| Docker · 在线安装 | [双架构初始化小包](https://github.com/Alicace/fbneo-plus-releases/releases/download/v1.7.0/100Play-Docker-1.7.0-online.zip) | [SHA-256](https://raw.githubusercontent.com/Alicace/fbneo-plus-releases/v1.7.0/Online-SHA256SUMS) |
| Docker · 完整套件 | [amd64 ZIP](https://github.com/Alicace/fbneo-plus-releases/releases/download/v1.7.0/100Play-Docker-1.7.0-06265b7-amd64.zip) · [arm64 ZIP](https://github.com/Alicace/fbneo-plus-releases/releases/download/v1.7.0/100Play-Docker-1.7.0-06265b7-arm64.zip) | [SHA-256](https://raw.githubusercontent.com/Alicace/fbneo-plus-releases/v1.7.0/Docker-SHA256SUMS) |

升级前请存档、退出游戏和投屏，并备份存档与配置。飞牛用户在「应用中心」沿用原渠道升级，保留应用数据。已装 1.7.0 内测版不会收到同版本更新提示。

游戏与 BIOS 需自备。使用 FBNeo 时，请由管理员在「核心管理」中联网安装。

## Docker 安装

适用于运行 64 位 Linux 的 Intel、AMD 和 ARM 设备。Docker 版使用本机账号，支持浏览器游玩和本地同屏。远程联机、NAS 投屏和 HDMI 直投请使用飞牛版。

**已有实例请先看[保留账号与存档升级](docs/Docker.md#已有安装如何升级)**。原目录、`.env`、`auth/`、`roms/` 和项目的 `state` 数据卷要一起保留。不要重新初始化或删除卷。

### 在线拉取

[下载在线运行配置](https://raw.githubusercontent.com/Alicace/fbneo-plus-releases/v1.7.0/compose.yaml) · [下载免填参数的 ZIP 下载器](https://raw.githubusercontent.com/Alicace/fbneo-plus-releases/v1.7.0/compose-download.yaml) · [查看公开镜像](https://github.com/Alicace/fbneo-plus-releases/pkgs/container/100play)

**只想先下载镜像**，在 Docker 中搜索或拉取 `ghcr.io/alicace/100play:1.7.0`。同一地址自动选择 AMD64 或 ARM64，也可用终端执行下面的命令。

```sh
docker pull ghcr.io/alicace/100play:1.7.0
```

**要启动并登录**，请先创建本机账号和 HTTPS 证书。初次安装没有默认密码。

1. 下载并解压[初始化小包](https://github.com/Alicace/fbneo-plus-releases/releases/download/v1.7.0/100Play-Docker-1.7.0-online.zip)到新的非公开目录。需要 Docker Compose V2、Python 3 和支持 `req -addext` 的 OpenSSL。
2. 在解压目录执行下面的命令。按提示输入 NAS 固定局域网 IPv4、所有者账号、可选普通成员和各自的密码。脚本会生成本机 HTTPS 证书和 `.env`。此步骤只做一次。

```sh
sha256sum -c SHA256SUMS
chmod u+x bin/initlocal-*
sudo python3 -I setup.py
```

3. 在 Docker 的 Compose 编辑器选择**刚才的目录**，加载该目录的 `.env`，粘贴以下配置并启动。Docker 会按 CPU 架构拉取镜像。小包已附[相同配置](compose.yaml)，用终端安装可直接跳到下方启动命令。

```yaml
services:
  play:
    image: ghcr.io/alicace/100play:1.7.0
    pull_policy: missing
    user: "10001:10001"
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    tmpfs: ["/tmp:size=128m,mode=1777,noexec,nosuid,nodev"]
    ports:
      - "${PLAY_IP:?缺少局域网地址}:18640:18640"
    environment:
      FBNEO_LAN_IPV4: "${PLAY_IP:?缺少局域网地址}"
      FBNEO_PLAYER_MODE: docker-direct-tls
      FBNEO_PLAYER_ORIGIN: "https://${PLAY_IP:?缺少局域网地址}:18640"
      FBNEO_PLAYER_OWNER: "${PLAY_OWNER:?缺少所有者账号}"
    volumes:
      - type: volume
        source: state
        target: /data
      - type: bind
        source: ./auth
        target: /run/fbneo-auth
        read_only: true
        bind:
          create_host_path: false
      - type: bind
        source: ./roms
        target: /roms
        read_only: true
        bind:
          create_host_path: false
    healthcheck:
      test: ["CMD", "/entry", "health"]
      interval: 20s
      start_period: 30s
      timeout: 5s
      retries: 3
    stop_grace_period: 30s
    restart: "no"

volumes:
  state: {}
```

```sh
sudo docker compose config -q
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
```

等状态显示 `healthy`，核对[证书指纹](docs/Docker.md#访问与证书)后，打开脚本给出的地址，例如 `https://192.168.1.30:18640/`。游戏放到 `roms/`，用所有者账号重新扫描。NAS 重启后回原目录执行 `sudo docker compose start`。

<details>
<summary><strong>无法访问 ghcr.io？展开复制自动下载 ZIP 的 Compose</strong></summary>

**粘贴 Compose 下载完整安装包**　新建一个空项目，把下面的配置贴到 Docker 的 Compose 编辑器，或直接使用 [compose-download.yaml](compose-download.yaml)。选择支持相对路径的项目目录，启动一次即可自动识别架构、下载、校验并解压。下载器只挂载 `./download`，无需访问 Docker 套接字。

```yaml
services:
  download:
    image: python:3.13-alpine@sha256:2dafa4c95926379dcc636436837cce19e084c7c42cf65f141e011529febca06e
    read_only: true
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    restart: "no"
    volumes: ["./download:/out"]
    entrypoint: ["python3", "-I", "-u", "-c"]
    command:
      - |
        import hashlib, os, pathlib, platform, tempfile, urllib.request, zipfile
        cpu = platform.machine()
        arch = {"x86_64":"amd64", "aarch64":"arm64", "arm64":"arm64"}.get(cpu)
        if not arch:
            raise SystemExit("不支持的架构 " + cpu)
        sha = {
            "amd64":"de19c8222a3d9c9f5cfd74195161b0fd465e5feda6f1acd6a59ff3dcf41ffbee",
            "arm64":"b46f371d3172a23396736979463bd070c2d5a31dbe1dbb23baba46281b5f6c50"
        }[arch]
        base = "https://github.com/Alicace/fbneo-plus-releases/releases/download/v1.7.0/"
        name = "100Play-Docker-1.7.0-06265b7-" + arch
        out = pathlib.Path("/out") / name
        if os.path.lexists(out):
            raise SystemExit("已存在，未覆盖。请检查 download/" + name)
        print("正在下载 " + name)
        with tempfile.TemporaryDirectory(dir=out.parent) as work:
            tmp = pathlib.Path(work)
            h = hashlib.sha256()
            with urllib.request.urlopen(base + name + ".zip", timeout=120) as r, (tmp/"kit.zip").open("xb") as f:
                while block := r.read(1024*1024):
                    f.write(block)
                    h.update(block)
                    if f.tell() % (64*1024*1024) == 0:
                        print(f.tell() // 1048576, "MiB")
            if h.hexdigest() != sha:
                raise SystemExit("下载校验失败，未解压。")
            with zipfile.ZipFile(tmp/"kit.zip") as z:
                z.extractall(tmp)
            (tmp/name/"bin"/("initlocal-" + arch)).chmod(0o755)
            (tmp/name).rename(out)
        print("校验通过。请进入 download/" + name + " 阅读 README.md。")
```

看到「校验通过」并退出是正常结果。进入项目下 `download/100Play-Docker-1.7.0-06265b7-架构/`，按[完整套件安装步骤](docs/Docker.md#完整套件安装)载入镜像并完成首次建号。如果系统无法拉取 Python 镜像或访问 GitHub，可在电脑下载上表对应的 ZIP，再复制到 NAS 解压。

</details>

## 电视与投影

- **有 HDMI 输出的兼容 NAS**　用 HDMI 线接电视或投影仪，手柄接 NAS，在手机上选游戏并使用 HDMI 直投。无需在电视安装助手。
- **安卓电视或投影仪**　在「TV 模式」下载并安装助手。想免 PIN 重连，请更新至版本码 1060726，解除旧授权，再从飞牛桌面重新配对。可选仅本次、7 天、30 天或长期。长期授权让电视使用绑定玩家有权访问的游戏和存档，请只在私人设备上启用。

两种方式均属于飞牛版 TV 高级功能。

## 这次更新了什么

新版统一了手柄的方向键、摇杆和按下反馈。联机访客的「选择／投币」和「开始」在左侧方向区上方。改进多设备进度冲突保护、旧档恢复、家庭成员权限和 ARM64 启动。[查看 10 项更新及升级注意事项](CHANGELOG.md)

## 高级功能

> **新版高级功能免费试用 1 个月。** 符合条件的账号和设备可在「高级功能」中领取。试用结束后，如需继续使用高级功能，需订阅开通。到期不自动扣费，免费功能照常使用。

| 功能 | 可以怎么玩 |
| --- | --- |
| **DOS · js-dos** | 打开兼容的 DOS 游戏包，用键盘和鼠标重温经典电脑游戏。 |
| **Flash · Ruffle** | 在浏览器中直接运行兼容的 SWF 小游戏。 |
| **H5** | 添加完整的网页游戏文件夹，从游戏库启动，保留原有素材和目录结构。 |
| **PSP · PPSSPP** | 支持兼容的 ISO / CSO 镜像。属于实验功能，需管理员启用，性能取决于设备与浏览器。 |
| **ONS** | 导入完整的 ONS 游戏目录，体验文字、立绘和配乐。管理员可在「核心管理」安装运行组件。 |
| **吉里吉里2 · KiriKiri2** | 运行兼容的剧情游戏。内置基础引擎，部分游戏或手机环境需另装扩展组件。 |
| **TV 模式** | 可用 HDMI 直投，或在安卓电视或平板安装 100Play TV 助手。配对后，可从电视游戏库直接玩，也可让 NAS 运行游戏、把画面和声音投到大屏，用手机当手柄。 |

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

以下以飞牛版为例。Docker 用户请将游戏放在 `roms/`。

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

[更新日志](CHANGELOG.md) · [版本信息](version.json) · [当前版本校验值](SHA256SUMS) · [历史版本校验值](checksums/)
