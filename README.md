# PT Relay

PT Relay 是一个 Chrome 和 Edge 扩展。打开种子详情页，选好目标站点，扩展会把标题、简介、分类和种子文件带到发布页。你可以逐项修改，最后由你点击发布。

[下载安装包](https://github.com/akiyunore/PT-Relay/releases/latest) · [查看站点适配表](SITES.md) · [反馈问题](https://github.com/akiyunore/PT-Relay/issues)

[让 AI 帮我部署](#写给-ai)

## 2.1.0 更新

新增 ColaPT 双向转种与 PTGTK 转入，改进三页反馈和预填提示。ColaPT 转出时优先使用手选种子，否则通过站点的直链按钮自动获取。**临时个人直链会复制到剪贴板，请勿分享。** 发布前请核对资源分类和音频编码。

## 第一次使用

1. 下载 `pt-relay-2.1.0.zip`，解压到一个以后不会移动的目录。安装扩展不需要 Docker 或用户脚本。
2. 打开 `chrome://extensions` 或 `edge://extensions`，启用开发者模式，点击「加载已解压的扩展程序」，选择直接包含 `manifest.json` 的目录。
3. 在「站点管理」里勾选常用站点，点击「授权已选站点」。新安装时没有预选站点。刷新已经打开的详情页，如果同一站点还运行着其他转种脚本，建议先停用，避免重复填表。

## 从详情页转种

只转一个站时，点「提取资源信息」，选目标站，再点「转入此站」。想先改标题或检查截图，可以勾选「预转」。转多个站时，点「群转」，在来源页右边新开的标签里核对站点和内容。某个站的标题格式不同，可以用「单站独立覆盖」单独修改。

查重默认使用 IMDb 编号。没有编号时，打开「多站查重」，勾选「改用手动标题」，输入片名后再查。只想查一个站也可以。请打开搜索结果核对版本、分辨率和发布组，并遵守来源站的转载限制和目标站的发布规则。

如果你想知道自己的下载器里已经有哪些站在做种，先接入下方的媒体服务，再点「辅种检测」。扩展会读取来源种子，把哈希和文件清单发给你选定的服务。检测优先使用种子内部名称，网页标题不同也能比对。检测可能占用来源站的种子下载次数。

从来源页带着有效检测结果进入群转时，已确认或疑似已有的站点默认不选。结果不完整时，先展开「辅种明细」看哪些节点没有返回结果。下载器里没找到这条任务，目标站仍可能有人发过，发布前还要查重。

## 已适配站点

[完整表格](SITES.md)共 192 个条目，包含独立候选区和查询入口。转出、转入、搜索分别接入了 178、164、187 项。下表举例说明各站可用的功能，实际以站点页面和账号权限为准。

| 站点 | 转出 | 转入 | 搜索 |
| :--- | :---: | :---: | :---: |
| 1PTBA | 支持 | 支持 | 支持 |
| DStudio | 支持 | 不支持 | 不支持 |
| HDHome | 支持 | 支持 | 支持 |
| HDTime | 支持 | 支持 | 支持 |
| MTeam | 支持 | 支持 | 支持 |
| OurBits | 支持 | 支持 | 支持 |
| U2 | 支持 | 不支持 | 支持 |
| YemaPT | 不支持 | 支持 | 不支持 |

## 用 Docker Compose 部署媒体服务

需要辅种检测、MediaInfo、BDInfo 或视频截图时，再安装媒体服务。服务可以连接多个 qBittorrent 5.x 和 Transmission 4.x 实例，读取任务和挂载的文件，不会替你启动或停止做种。

Compose 指定的 Docker Hub 镜像为 [akiyunore/pt-relay-media:2.1.0](https://hub.docker.com/r/akiyunore/pt-relay-media)（Linux amd64）。其他架构请先确认兼容性。如果镜像暂时无法拉取，下载本次发布的 `pt-relay-2.1.0-source.zip`，在 `media-service` 目录执行 `docker build -t pt-relay-media:local .`，再在部署目录的 `.env` 中设置 `MEDIA_IMAGE=pt-relay-media:local`。

### 先改下载目录

新建一个私有目录，把 [compose.yaml](compose.yaml) 放进去。将文件里的 `/srv/downloads` 改为实际下载目录。使用默认设置时，只能从 Docker 主机访问。原先用 JSON 部署的用户请保留原来的 Compose 和状态卷，不要直接覆盖。

如果服务装在 NAS 上，想从电脑通过可信内网访问，可在同目录新建 `.env`。把下面两处 IP 换成 NAS 的内网地址。内网 HTTP 不加密，不要把这个端口映射到公网。

```dotenv
MEDIA_BIND=192.168.1.10
MEDIA_ORIGIN=http://192.168.1.10:8795
MEDIA_ALLOW_LAN_HTTP=true
```

<details>
<summary>查看带注释的 Compose 示例</summary>

```yaml
# 新安装：保存为 compose.yaml，先修改 MEDIA_ROOT，再运行 docker compose up -d。
# 默认使用 Docker Hub 的 Linux amd64 镜像。使用本地构建时可在 .env 设置 MEDIA_IMAGE。
x-image: &media-image "${MEDIA_IMAGE:-akiyunore/pt-relay-media:2.1.0}"

services:
  # 只为首次密码文件准备目录权限。仅修改这个目录本身，不递归操作，不挂载媒体目录。
  prepare:
    image: *media-image
    user: "0:0"
    entrypoint: ["chown", "1000:1000", "/bootstrap"]
    network_mode: none
    read_only: true
    cap_drop: [ALL]
    cap_add: [CHOWN]
    security_opt: [no-new-privileges:true]
    volumes:
      - ./credentials:/bootstrap

  # 挂错卷或清空状态卷后，遇到遗留密码文件就停止启动，避免主服务不断重启。
  # 先用 docker compose logs check-admin 查看恢复说明。不要直接删除旧密码文件。
  check-admin:
    image: *media-image
    depends_on:
      prepare:
        condition: service_completed_successfully
    command: ["node", "/app/server.mjs", "--check-bootstrap"]
    network_mode: none
    read_only: true
    cap_drop: [ALL]
    security_opt: [no-new-privileges:true]
    environment:
      MEDIA_BOOTSTRAP_DIR: /bootstrap
    volumes:
      - state:/state:ro
      - ./credentials:/bootstrap:ro

  media:
    image: *media-image
    depends_on:
      check-admin:
        condition: service_completed_successfully
    init: true
    restart: unless-stopped
    read_only: true
    cap_drop: [ALL]
    security_opt: [no-new-privileges:true]
    mem_limit: 1536m
    pids_limit: 80
    cpus: 2
    environment:
      # 多台设备接入同一扩展时，请为每台设备设置不同的 ID。
      MEDIA_ID: "${MEDIA_ID:-media-01}"
      # 默认只允许本机访问。NAS 示例：在 .env 同时设置下面三项：
      # MEDIA_BIND=192.168.1.10
      # MEDIA_ORIGIN=http://192.168.1.10:8795
      # MEDIA_ALLOW_LAN_HTTP=true
      # 仅限可信内网。使用 HTTPS 反代时填实际 https://域名，保留 false。
      MEDIA_ORIGIN: "${MEDIA_ORIGIN:-http://127.0.0.1:8795}"
      MEDIA_ALLOW_LAN_HTTP: "${MEDIA_ALLOW_LAN_HTTP:-false}"
      MEDIA_BOOTSTRAP_DIR: /bootstrap
    ports:
      # 改宿主端口时，把 MEDIA_ORIGIN 中的端口一同改掉，右侧容器端口保持 8795。
      - "${MEDIA_BIND:-127.0.0.1}:8795:8795"
    tmpfs:
      - /tmp:size=32m,noexec,nosuid
    volumes:
      # 保存管理员摘要、下载器、令牌和报告。升级时保留此卷，不使用 down -v。
      - state:/state
      # 首次启动后查看同目录的 credentials/initial-admin.txt：第一行用户名，第二行密码。
      # 在「服务配置 → 管理员账号」保存后自动删除该文件。不要共享此目录。
      - ./credentials:/bootstrap
      - type: bind
        # 必改：将 /srv/downloads 换成宿主机实际下载目录，也可以在 .env 设置 MEDIA_ROOT。
        source: "${MEDIA_ROOT:-/srv/downloads}"
        # 服务配置中填写容器路径 /downloads；下载器路径不同时设置对应目录。
        target: /downloads
        read_only: true
        bind:
          create_host_path: false
volumes:
  state:
```

</details>

### 启动和首次登录

在 `compose.yaml` 所在目录运行：

```bash
docker compose config --quiet
docker compose up -d
docker compose ps -a
```

`prepare` 准备目录，`check-admin` 只读检查状态卷和初始密码文件。两者显示 `Exited (0)` 属于正常情况。等 `media` 启动后，打开同目录下的 `credentials/initial-admin.txt`。第一行是用户名 `admin`，第二行是随机密码。不要把这个文件放到共享目录或发到 Issue。

打开 [本机管理页](http://127.0.0.1:8795)，或使用上面设置的 NAS 地址。在「服务配置 → 管理员账号 → 修改账号」里输入当前密码，设置自己的用户名和密码。密码非空即可，最多 300 个字符。保存后初始文件会删除，所有管理页面都需要重新登录。重启容器不会重置密码。

### 状态卷为空，初始密码文件仍在

如果 `check-admin` 退出码为 1，先运行 `docker compose logs check-admin`。切换目录、修改 Compose 项目名或挂错卷，都可能让原来的数据看起来像消失了。先找回原项目和状态卷，不要删除密码文件或执行 `down -v`。

只有确认原卷已删除、旧密码已失效、`credentials` 目录没有被其他实例共用，且确实要重新初始化时，才在部署目录运行以下命令。此操作不能找回原来的下载器配置、令牌或报告。

```bash
docker compose stop media
docker compose run --rm --no-deps media node /app/server.mjs --archive-stale-initial
docker compose up -d
```

第二条命令成功后再运行第三条。归档只接受空状态卷和符合初始密码格式的普通文件。旧文件会移到 `credentials/retired-随机后缀/`，不会被覆盖。请妥善保管备份。重新启动后，用新生成的 `credentials/initial-admin.txt` 登录。

### 连接下载器和扩展

1. 登录后进入「服务配置」，填写容器能访问的下载器地址。qBittorrent 填 Web UI 地址，Transmission 填完整 RPC 地址。容器里的 `127.0.0.1` 指容器自身。
2. 配置路径映射。例如，下载器显示 `/data/movies`，这批文件在宿主机上是 `/srv/downloads/movies`，对应的容器路径就是 `/downloads/movies`。保存后点「测试连接」，再选一个文件试生成报告。
3. 在「API 令牌」里只授权要用的实例和操作。复制仅显示一次的令牌，打开扩展的「权限与诊断 → 媒体信息服务」，添加设备、服务地址和令牌，再授权验证。

升级前备份配置和 `state` 卷。卷内有下载器连接信息，删除卷会丢失已保存的设置。

## 写给 AI

想让 AI 帮忙部署，可以把下面这段话发给它：

> 请阅读 https://github.com/akiyunore/PT-Relay 的 README 和 Compose 示例，帮我部署 PT Relay。先问我想用哪些功能、装在哪台设备上，以及有没有旧版。需要媒体服务时，请核对下载目录和访问地址，给我看准备修改的文件、端口和挂载，等我确认后再执行。密码和令牌由我自己填写。最后告诉我哪些步骤已经验证，哪些还需要我操作。

### 给部署助手的说明

先确认要装什么。只用转种预填、查重和群转，安装浏览器扩展就够了。辅种检测、生成媒体报告和视频截图需要媒体服务。反馈 Skill 单独安装，用户没有要求时跳过。

**安装扩展。** 从 [Releases](https://github.com/akiyunore/PT-Relay/releases) 选择对应版本的扩展 ZIP，别把源码包或反馈 Skill 当成扩展。有校验文件时先核对 SHA-256。解压到固定目录，请用户在 Chrome 或 Edge 中加载包含 `manifest.json` 的目录，自行选择并授权站点。升级前提醒用户导出设置，保留原安装路径。

**部署媒体服务。** 先检查目标机器的 Docker、Compose、端口占用和现有项目。请用户提供宿主机下载目录、下载器看到的路径，以及打算从哪里访问管理页。没有目标机器的操作权限时，只生成配置和命令，不要声称已经部署。

1. 新安装使用[带注释的 Compose 示例](compose.yaml)。核对镜像仓库、版本和主机架构，遇到示例名或未发布的标签就停下来确认。下载目录只读挂载到 `/downloads`。例如宿主机目录是 `/srv/downloads`，下载器显示 `/data/films`，同一批文件在容器中是 `/downloads/films`，就把这两个路径配成一组。
2. 默认只监听 `127.0.0.1:8795`。如果浏览器在电脑上、服务在 NAS 上，电脑的 `127.0.0.1` 指向电脑自己。请先和用户确认访问方式，再选择 SSH 隧道、可信内网地址或 HTTPS 反代。不要擅自开放公网端口。
3. 升级时先备份配置和状态卷，记录原镜像、项目名和挂载。旧版使用 JSON 启动时保留原 Compose，不要用新模板覆盖。不要执行 `docker compose down -v`，也不要为解决权限问题递归修改媒体库属主。
4. 用户确认后，在部署目录依次执行 `docker compose config --quiet`、`docker compose up -d` 和 `docker compose ps -a`。新模板的 `prepare` 和 `check-admin` 正常退出码均为 0，`media` 应持续运行。启动失败时先检查端口、挂载和日志，不要删除数据重试。若状态卷为空但有旧密码文件，先请用户核对原卷和项目名，未经确认不得归档。
5. 验证用户实际访问地址能打开登录页。新安装只检查 `credentials/initial-admin.txt` 是否存在，请用户在本机查看并登录，不要读取或回传文件内容。用户修改账号后，该文件消失是正常现象。下载器密码和 API 令牌也由用户在界面填写。

交付时列出访问地址、配置位置、实际镜像版本和回退方法。分别说明容器运行、网页登录、下载器连接和扩展验证的结果。未验证的项目直接标明，不要用真实发种来验收。

## 反馈站点问题

例如，发布页把 4K 选成了 1080p，反馈时请写明站点、扩展版本、操作步骤、实际选项和预期选项。标题里不用放资源名或详情页链接。

- 已安装扩展：点扩展图标，在「管理站点」旁打开「站点反馈」。按提示采集对应页面，检查脱敏预览，再打开 GitHub 草稿。附件由你选择是否上传，Issue 也由你提交。
- 使用支持 Skill 的助手：从 [Releases](https://github.com/akiyunore/PT-Relay/releases/latest) 下载 `pt-relay-feedback.zip`，把解压后的 `pt-relay-feedback` 文件夹放入助手的技能目录，例如 `~/.codex/skills/`。确认目录内有 `SKILL.md`。需要 Python 3.9 或更高版本，以及能只读检查指定页面的浏览器工具。这个 Skill 可以独立使用。

可以这样告诉助手：

> 用 $pt-relay-feedback 检查当前发布页的分辨率选项。预期是 4K，实际填成了 1080p。只在本地生成诊断包，先给我看摘要和附件清单，不要上传。

Skill 不预设提交仓库。需要提交时，请明确指定 [akiyunore/PT-Relay](https://github.com/akiyunore/PT-Relay/issues)，核对正文和附件后再授权。公开附件上传后就可能被其他人访问。不要上传种子、Cookie、passkey、下载链接、API 令牌或完整网页。只描述现象也可以。

## 上游项目与许可

PT Relay 的站点适配沿用了 Rick Lee 的 [EasyUpload 7.0.18](https://github.com/xheiop/easy-upload/tree/198ad8a873f77fbeb87eb5eaf3abeb293a23d517)（MIT）和 tomorrow505 及贡献者维护的 [Auto-Feed 2.1.1.5](https://github.com/tomorrow505/auto_feed_js/tree/a760348a9f8c9d7379b2b6d4e14f6b35e4afcd68)（GPL-3.0）。感谢两位作者和参与站点适配的贡献者。

媒体报告、原盘分析和截图功能的设计参考了 mirrorb 的 [minfo](https://github.com/mirrorb/minfo)（[参考版本](https://github.com/mirrorb/minfo/tree/a2cb3de9950780807aeedd65c223544444f94739)）。

媒体服务调用 [MediaInfo](https://mediaarea.net/MediaInfo)、[go-bdinfo](https://github.com/autobrr/go-bdinfo) 和 [FFmpeg](https://ffmpeg.org/) 生成技术报告或截图。

PT Relay 采用 [GPL-3.0-only](LICENSE)。上游版本、修改范围和第三方声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。对应源码随版本提供，下载时请选择 `pt-relay-2.1.0-source.zip`。
