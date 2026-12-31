# 100Play 1.7.0 · Docker 本地账号安装

适用于 Linux NAS，版本 `06265b7`。一个实例可以在首次安装时创建一个所有者和一个可选的普通成员。两人各用自己的用户名、密码和存档。普通成员可玩共享游戏，管理游戏库请使用所有者账号。登录页没有默认账号和自助注册入口。

完整套件附有[离线运行配置](compose-offline.yaml)。[下载器](../compose-download.yaml)用于下载完整套件，运行游戏请使用解压目录里的配置。

**已有本地账号的用户** 请先看文末「已有安装如何升级」。已有账号沿用原配置，无需飞牛登录。Docker 版支持本地同屏。

| 在哪里用 | 下载 | 校验 |
| --- | --- | --- |
| Docker · 在线安装 | [双架构初始化小包](https://github.com/Alicace/fbneo-plus-releases/releases/download/v1.7.0/100Play-Docker-1.7.0-online.zip) | [SHA-256](https://github.com/Alicace/fbneo-plus-releases/releases/download/v1.7.0/Online-SHA256SUMS) |
| Docker · 完整套件 | [amd64 ZIP](https://github.com/Alicace/fbneo-plus-releases/releases/download/v1.7.0/100Play-Docker-1.7.0-06265b7-amd64.zip) · [arm64 ZIP](https://github.com/Alicace/fbneo-plus-releases/releases/download/v1.7.0/100Play-Docker-1.7.0-06265b7-arm64.zip) | [SHA-256](https://github.com/Alicace/fbneo-plus-releases/releases/download/v1.7.0/Docker-SHA256SUMS) |

## 在线安装

镜像为 `ghcr.io/alicace/100play:1.7.0`。可以先执行 `docker pull ghcr.io/alicace/100play:1.7.0` 只下载镜像，首次启动前还需要运行初始化脚本。

把压缩包解压到本机专用的非公开目录，在含有本文件的目录打开终端。需要 Docker、Compose V2、Python 3 和支持 `req -addext` 的 OpenSSL。核对安装包外部摘要后执行以下命令，每一步成功后再继续。

```sh
sha256sum -c SHA256SUMS
chmod u+x bin/initlocal-*
sudo python3 -I setup.py
sudo docker compose config -q
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
```

按提示输入 NAS 固定局域网 IPv4、所有者、可选的一名普通成员及各自的密码。只有全新安装需要初始化。请在创建时决定是否需要普通成员。用户密码不写在 Compose 文件里。

等待服务显示 healthy。用脚本打印的 HTTPS 地址登录，例如 `https://192.168.1.30:18640/`。首次连接前，用 `openssl x509 -in 100Play.crt -noout -fingerprint -sha256 -dates` 查看指纹并和设备上的证书核对。请妥善保管私钥，证书不符时切勿输入密码。

把合法持有的游戏放进 `roms/`，确保 UID 10001 可读，然后用所有者账号重新扫描。仅在可信局域网使用。NAS 重启后在原目录执行 `sudo docker compose start`。

[查看可粘贴的运行配置](../compose.yaml)。如需重试请保留 .env 和 auth，跳过已经成功的初始化。

## 完整套件安装

### 1. 载入对应架构的镜像

把安装文件解压到 NAS 上一个**全新、非公开的本地目录**，在该目录打开终端。确认 `compose.yaml`、`setup.py`、镜像压缩包和 `bin/` 在同一级。使用标准 Linux Docker、Compose V2、Python 3 和支持 `req -addext` 的 OpenSSL。以下命令在本机执行，已用管理员终端时可省去 `sudo`。

```sh
uname -m
sudo docker compose version
```

先在含有 `SHA256SUMS` 的解压目录核对文件。全部显示 OK 后再执行下一步。

```sh
sha256sum -c SHA256SUMS
```

只运行与你的架构匹配的一组命令。镜像由本地文件导入，启动时禁止拉取。

**Intel 或 AMD，显示 x86_64**

```sh
chmod u+x bin/initlocal-amd64
sudo docker load -i 100Play-1.7.0-06265b7-linux-amd64.tar.gz
```

**ARM，显示 aarch64 或 arm64**

```sh
chmod u+x bin/initlocal-arm64
sudo docker load -i 100Play-1.7.0-06265b7-linux-arm64.tar.gz
```

### 2. 离线创建本机账号

仅在首次安装时执行一次。脚本需要管理员权限为容器用户设置私有文件的属主。请确认安装文件来自可信来源。

```sh
sudo python3 -I setup.py
```

1. 输入 NAS 的固定局域网 IPv4，例如 `192.168.1.30`。只填地址，不填协议和端口。
2. 输入所有者用户名。再输入一名普通成员用户名，或直接回车只建所有者。用户名区分大小写，长度 1 至 128，以英文字母或数字开头，后续还可用短横线和下划线。
3. 按提示为每个账号分别输入两次密码。密码不回显，至少 8 个字符，最多 72 个 UTF-8 字节。请记住各自的密码。

脚本自动选择同架构的 `bin/initlocal-*`，通过本机管道一次创建账号。密码不写入命令行、环境文件或安装日志。脚本遇到已有配置时会停止。首次创建后请保留原配置，再次运行脚本不能增补账号或重置密码。

### 3. 放入游戏并启动

把自己有权使用的游戏文件复制到本目录的 `roms/`，或先留空试登录。容器只读挂载此目录。确保 UID/GID `10001:10001` 可以进入子目录并读取文件。不要把整个 NAS、安装目录或 `auth/` 作为游戏库。

```sh
sudo docker compose config -q
sudo docker compose up -d
sudo docker compose ps
```

首次启动稍候再查 `sudo docker compose ps`，状态应变为 `healthy`。浏览器打开脚本打印的完整地址，例如 `https://192.168.1.30:18640/`。使用第 2 步创建的本机账号登录。游戏库暂时为空时，用所有者账号检查挂载目录并重新扫描。核对成员隔离时，可用另一个浏览器配置或单独的隐私窗口登录普通成员。

## 访问与证书

**第一次访问的证书**　安装脚本为所填 IP 生成有效期 365 天的本地自签名证书。首次访问前在 NAS 上查看公钥证书的 SHA-256 指纹。

```sh
openssl x509 -in 100Play.crt -noout -fingerprint -sha256 -dates
```

如设备尚未信任该证书，请通过可信途径传送公开的 `100Play.crt`，核对指纹后按设备的证书管理流程信任它。设备不接受本地自签名证书时，请先由管理员更换为受信任且包含该 IP 的证书。证书不匹配时不要输入密码。请勿发送 `auth/` 里的任何文件。

## 停止、再启动与保留数据

```sh
sudo docker compose stop
sudo docker compose start
```

此套件沿用手动启动。NAS 重启后可在原目录执行 `sudo docker compose start`。只在可信局域网中直连，固定使用安装时的 IP 和端口 18640。不要改用 HTTP、其他主机名或转发用户身份的代理。

| 需要保留的内容 | 用途 |
| --- | --- |
| `.env` | 记录项目名、架构、IP 和所有者。沿用同一个项目名才能继续使用原数据卷。 |
| `auth/` | 私有账号配置、证书、私钥和健康检查凭据。目录权限 0700，内部文件 0600，属主和属组均为 10001。 |
| Compose 命名卷 `state`，容器路径 `/data` | 保存应用数据和玩家进度。首次启动后会绑定原所有者。 |
| `roms/` | 只读游戏来源，位于命名卷之外。 |

迁移前先停机，将上述资料配套保存在安全位置。不要执行 `docker compose down -v`，也不要用重新初始化替代恢复原账号。手动替换到期证书时先停机，只更换 `auth/tls.crt`、`auth/tls.key` 和对应的公开副本 `100Play.crt`，保留原目录和文件权限。证书须为匹配当前 IP 的 PEM 证书，密钥须与之匹配。

**启动异常时**　确认 NAS 已持有所填 IP，18640 端口未被占用，系统时间正常。离线套件的镜像标签须为 `100play:1.7.0-06265b7-amd64` 或 `100play:1.7.0-06265b7-arm64`。此套件按标准 Linux Docker 的 UID 映射配置。采用用户命名空间重映射或无根模式时，请先核对容器内的目录属主。账号和数据目录需要支持 Unix 权限及硬链接的文件系统。

## 已有安装如何升级

**在线镜像升级**　先按下方第 2 步停机并备份。使用标准在线配置时，在原目录只更新镜像版本，保留项目名和卷。依次执行 `sudo docker compose config -q`、`sudo docker compose pull play`、`sudo docker compose up -d play` 和 `sudo docker compose ps`，再核对旧账号、游戏库与存档。无需载入离线镜像。

**完整套件升级**　适用于此前通过同一套 Compose 本地账号方案安装的用户。若原来用的是飞牛 FPK，不能直接套用本流程。

1. 在新目录解压与旧实例架构一致的 ZIP。在新目录运行 `shasum -a 256 -c SHA256SUMS` 或 `sha256sum -c SHA256SUMS`，全部通过后只执行第 1 节对应的镜像载入命令。
2. 等所有玩家存档退出。在**原安装目录**执行 `sudo docker compose stop play`，备份原 `compose.yaml`、`.env`、`auth/`、`100Play.crt`、项目对应的 `state` 命名卷和独立的 `roms/`，保留原镜像。确认可以恢复。
3. 在原目录沿用原项目名、账号、IP、挂载和卷。使用标准配置时只用新版 `compose.yaml` 替换旧文件。若曾定制配置，先核对差异，再更新镜像标签。不要重新运行 `setup.py`，不要删除数据卷。
4. 在原目录执行以下命令，等待健康检查通过后，用原账号登录，确认旧游戏和存档可读，再试存新档并重启复查。

```sh
sudo docker compose config -q
sudo docker compose up -d --pull never --force-recreate play
sudo docker compose ps
```

若出现全新实例或找不到旧档，先停止写入，核对原 Compose 项目名、数据卷与账号配置。需要回退时，先停机，再将镜像、配置和数据卷按同一份备份配套恢复。
