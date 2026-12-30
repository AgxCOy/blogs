---
title: 自组服务：让老机器“物尽其用”
published: 2025-06-18
updated: 2026-12-24
description: 
tags:
  - 串流
  - Docker
  - ImmortalWrt
category: 灵机一动
# origin: https://github.com/silvaire-qwq/miracle
---

之前偶然借助 Hyper-V 得知了 RemoteApp 这项功能，可以无缝使用另一台机分享的 App，听起来很诱人。后来我得知有高校确实借此提供正版软件，“服务共享”也就成了我的折腾方向。如今一切造物的工已闭，我的小局域网终于成熟，我决定翻新一下本文。~~也是避免自己遗忘。~~

## 最初的尝试是串流

RemoteApp 的基础是 RDP 远程桌面。最初搞远程主要为了性能分摊——我把 Adobe 全家桶搬去服务端，这样我就不需要烧手里的轻薄本了——它曾因为负载太高、散热鸡肋，烧坏过主板。

后来，我把《原神》和《崩坏：星穹铁道》也搬了过去，但 RDP 并不适合这两个游戏——远控的鼠标并不记录位移，只改变坐标。于是我向搜索引擎提问。结论：还真有人搭起来自己的“云原神”，**通过 Moonlight 串流**。

::: details 首先还是讲讲如何 RDP 远控
对于服务端，需要开启 Windows 的远程桌面功能。Linux 和 macOS 或许也有 RDP 服务端，但通常不会作为远程桌面的首选。

远程控制选项可在以下两个入口找到（以 Win10、11 为准，不推荐“开发人员设置”）：

- 设置—系统—远程桌面，启用之（顺便根据指引把“睡眠”禁用掉、把“网络发现”打开）；
- 打开`sysdm.cpl`（系统属性）的“远程”选项卡，允许远程连接、勾上“仅允许运行使用网络级别身份验证的远程桌面的计算机连接(建议)”选项。

对于客户端，可以通过 Windows 自带的`mstsc`、安卓的 Windows App（原名“RD 桌面”）、Linux 的 FreeRDP 和 Remmina 等工具连上服务器。

通常来说直连服务端是和向日葵一样的，给你整个桌面。若要像开篇那样只操作某款软件，那么建议服务端借助 [RemoteAppTool](https://github.com/kimmknight/remoteapptool) 工具分发 RDP 配置。客户端拿到 RDP 文件，用`mstsc`之类工具打开它，就可以爽用了。（附[英文版一条龙教程](https://github.com/kimmknight/remoteapptool/wiki/Create-a-RemoteApp-and-use-it-on-another-computer)）
:::

由于这套模式已被我验证过异地可行，因此我的讲述会很简略。需要详细指引的还请参阅[知乎专栏](https://zhuanlan.zhihu.com/p/718510054)。

::: details 服务端 Sunshine
N 卡 GameStream 一是不再维护二是并不泛用，现如今统一推荐 Sunshine。我倾向于安装版`installer.msi`。另外请认准平台`Windows`和 CPU 架构`AMD64`。安装后打开 Sunshine。

首次启动需要配置账密。接下来放一下我的设置。

- 我已经很久没有 Use my English 了。首先自然是改中文（
- Input 板块
  - 需要**启用手柄输入**。
  - 我没米，用`ViGEmBus`驱动。
  - 模拟`Xbox 360`手柄。买了 HID 驱动的或许可以选个更好用的。

我串流基本上就玩玩米游。如今原、铁、绝均有热手柄切换，模拟 X360 手柄足以应对多数的游戏内操作，并不需要第三方 Moonlight。

另注：若需要 frp 穿透串流服务，**建议直接在本机上运行 frp 客户端**。不要指望软路由或内网其他主机代传数据包——稳定性很差。
:::

::: details 客户端 Moonlight
Moonlight 官网：[moonlight-stream.org](https://moonlight-stream.org/)。其中安卓端还可以从 Google Play 获取。

同样的，放一下我的设置：画面 720p、60 fps、10 Mbps（走公网不要太高，在家玩就看设备能吃多高负载）；在触摸屏上显示虚拟手柄。
:::

我现有的条件并不需要像参考专栏那样，讨论手柄、电视、虚拟屏幕。到目前为止只需要确认：Moonlight 找得到服务端吗？PIN 配对能过吗？能点进 Desktop 显示服务端的桌面吗？**如果不能，首先检查两边是怎么设置的**。若是最简单的情形都搭不起来，别的讨论自然也就没必要了。

## 从 NAS 到家里云

有一说一，NAS 这品类多少有种智商税的感觉。!!要说硬件吧，都说 J1900、N100 云云，是为省电么？然后 SATA 接口（奢侈点还可以是 NVMe、PCIe）多几个，就成了炙手可热的 NAS 主板。要说软件吧，群友们说卖点在于“省心不折腾”，我看群晖还是太弱保软了。当然，手握 TB 级大大大仓库，谨慎点无可厚非。!! 我反正不太信任所谓的“成品 NAS”。所以我打算自己折腾。……本来是这样的。

然鹅 2025 年折腾半天小主机，最大的短板甚至不是没米买不起硬盘，而是接口太少。没办法，数据仓库只能改装成数据灵车，转型“提供服务”的家里云了。

### 刷机

多少也是玩过 Linux 的，发行版不需要纠结。萌新的话，可以阅读[这篇教程](https://zhuanlan.zhihu.com/p/698434939)先装个 Ubuntu Server 玩玩。不过教程的版本已经跟不上了，推荐最新版 26.04 LTS。放心，安装过程没什么区别。

::: details 题外话
“话说 Arch Linux 是怎么变成 Linux 界原神一样的存在的（”  
“非要归结大概是对某些特殊人群的刻板印象”  
“用 Arch 的都是小男娘是吧（”  
……
:::

装完系统需要装 Docker。**除`nginx`外，下面列的所有 Web 服务均通过 Docker 容器运行**。所幸，Docker 官方文档也针对 Ubuntu 写了[明确的教程](https://docs.docker.com/engine/install/ubuntu/)。

### 反向代理：Nginx
服务一多，记端口就成了烧心的事。利用 nginx，至少可以有个主页用来导航。当然，更优雅的方式自然是域名。

```nginx
server {
        listen 80;
        listen [::]:80;
        server_name agnas.lan;  # why not both?

        root /var/www/html;
        index index.html index.htm;
        location / {
                try_files $uri $uri/ =404;
        }
}
```

nginx 装完，默认会在`/var/www/html`（如上所示，由`root`指定）塞`index.html`（优先加载这个）。让 Copilot 帮你写一个 [LinkTree 数字名片式](https://static.agxcoy.shimakaze.org)的导航主页应该不难？

上面的`server`块有一句`server_name agnas.lan`。这句交代 nginx：客户端得**访问这个域名才会有主页看**。若客户端**直接输入 IP，它就会报 404**：因为我没给 IP 访问写`server`块，莫得资源给你。这样就实现了基本的访问控制。

> docker 部署 nginx 只暴露`nginx.conf`，要写`server`块翻来翻去怪麻烦的。我寻思还是直接装在宿主系统方便。这样可以对每个服务都做拆分，`/etc/nginx/conf.d`里一个服务对应一个`.conf`，利好我增删改。

### 文件共享：WebDav
在“共享\*音频\*资源”这件事上，最让我难以接受的事就是元数据刮削。歌曲依据下载平台不同，内嵌的元数据标准不一甚至根本没有；同人音声 / ASMR 更是几乎只能手动整理——而这注定是个吃力不讨好的工作。

对于我这种家庭网络，费心整理这些资源有什么好处么？文件名已经足够充当标题，直接找出来听不就好了。这么一想，成品 NAS 那样的 GUI 资源管理器确实是方便。最终我选择相信大肥鱼，搭建一个折中的方案：WebDav Server 搭配安卓的 AIMP 应用。

```yml
services:
  webdav:
    image: rclone/rclone:latest
    container_name: webdav
    restart: unless-stopped
    command: serve webdav /data --addr 0.0.0.0:8080 --user <NAME> --pass <P@SSWORD>
    ports:
      - "127.0.0.1:3072:8080"
    volumes:
      - <DIR PATH>:/data
```

由于 Docker 有可能绕过`ufw`（此外它不支持`nftables`），安全起见只把容器暴露在本地回环。外边的设备如何访问？前面装的 nginx 正好拿来反代。另外 AIMP 播放时要先读整个文件，建议放宽传输的时延`proxy_xxxx_timeout`和流量控制。

### 流媒体：Jellyfin
AIMP“先读整个文件”还是太原始了，不妨再搭一个流媒体音像库。开源方案中大概只有 Jellyfin 没有乱七八糟的 Premium 订阅。但反过来，Emby 和 Plex 或许更舒心一点？

我没有看电影的需求，利用 Jellyfin 不过是托管**零散的视频——“家庭视频和照片”类型媒体库**就足够了。DLsite 下载的音声可以用`dvtag`批量刮削，总归也能享受到**专辑般的体验——用“音乐库”来管理**。**电子书则不推荐用 Jellyfin 托管**，阅读体验很差。

```yml
services:
  jellyfin:
    image: nyanmisaka/jellyfin:latest
    container_name: jellyfin
    network_mode: "host"
    volumes:
      - jellyfin-config:/config
      - jellyfin-cache:/cache
      - <READ ONLY SRC>:/media:ro,nosuid,nodev  # FOR LTS COLLECTION
      - <READ WRITE SRC>:/expansion   # FOR WATCH-THEN-DELETE
      # - /dev/dri/renderD128:/dev/dri/renderD128
      - type: bind
        source: /usr/share/fonts/opentype
        target: /usr/local/share/fonts/custom
        read_only: true
    devices:
      - /dev/dri/renderD128:/dev/dri/renderD128:rw
      #- /dev/dri/card0:/dev/dri/card0
    restart: 'unless-stopped'
    #environment:
    #  - JELLYFIN_PublishedServerUrl=http://localhost:8096
    extra_hosts:
      - 'host.docker.internal:host-gateway'
volumes:
  jellyfin-cache:
    driver: local
  jellyfin-config:
    driver: local
```
对于 Jellyfin 而言，它只需用到渲染节点，`cardX`并不必需。我的家里云是开篇那台轻薄本，所谓的锐炬核显。大多数 NAS 也是依托 Intel 核显，那么 nyanmisaka 佬的开箱即用镜像就很合适，已经装好核显驱动了。但需要注意：在 Dashboard 转码设置里，**你能启用的解码格式取决于硬件支持什么格式**。换言之，核显也是分档次的。

```bash
ubuntu@agnas:~$ sudo docker exec -it jellyfin /bin/bash
root@agnas:/# /usr/share/jellyfin-ffmpeg/vainfo
```

Jellyfin 除了要反代根路由之外，`/socket`需要单独配置。可以抄一下[官方文档](https://jellyfin.org/docs/general/post-install/networking/reverse-proxy/nginx/)。

### 电子书库：Kavita
刚刚提到，Jellyfin 并不适合托管电子书。虽然它集成了`jellyfin-plugin-bookshelf`，引入了书库，但：
- `cb*` `epub` `pdf`均是左右翻页，并且调整不了；
- 展示的书架完全基于文件树——它甚至不像专辑那样同系列聚合。

~~一开始我甚至在吐槽它不支持`txt` `doc(x)`，但找来找去发现类似项目都不支持，那只能归结为我的问题了。~~

不好用那自然要找替代品。自建社区里普遍推荐 Kavita 作为电子书库，上手之后发现其实也没那么难。

```yml
services:
  kavita:
    image: jvmilazz0/kavita:latest
    container_name: kavita
    restart: unless-stopped
    volumes:
      - kfc-cfg:/kavita/config
      - /mnt/expand/Books/Comics:/manga:ro
      - /mnt/expand/Books/Texts:/books:ro
    environment:
      - TZ=Asia/Shanghai
    ports:
      - "127.0.0.1:20010:5000"

volumes:
  kfc-cfg:
```
事实上暴露到公网的服务理应约束各种权限才是。但我原本托管 compose 配置的仓库找不回来了（Liteyuki Gitea 似了），莫得抄我干脆就摆烂了。书库服务我是用 frp 穿透，10Mbps 阅读体验还可以。

文件组织并不需要花太多精力，用 PowerShell 批量重命名都足够应付。通常来说，不特意去写`ComicInfo.xml`的话，只需要让同系列漫画遵循`漫画名 v第几卷 c第几章.*`就可以了。像`To Love Ru v09 c071-079.cbz`。更详细的命名规则参见[官方文档](https://wiki.kavitareader.com/guides/scanner/managefiles/)。

### 杂七杂八

- PiGallery 2：撰写的时候发现它（对我）已经不是刚需了，所以就不贴我的垃圾配置了。

> 倒是官方的 [compose.yml](https://github.com/bpatrik/pigallery2/blob/master/docker/docker-compose/default/docker-compose.yml) 和 [nginx.conf](https://github.com/bpatrik/pigallery2/blob/master/docker/docker-compose/default/nginx.conf) 借鉴价值更大一些。

- qbittorrent-nox：把 [docker-qbittorent-nox](https://github.com/qbittorrent/docker-qbittorrent-nox) 仓库搞下来，改一下环境变量`.env`，跑起。

::: details 根路由反代
[官方 Wiki](https://github.com/qbittorrent/qBittorrent/wiki/NGINX-Reverse-Proxy-for-Web-UI) 的 nginx 反代基于子路由`/qbt/`。但我都配置内网域名了，当然更希望直接从域名登录 WebUI。

但这样有个问题：从 LinkTree 主页跳转过来会导致跨域（`qbit.agnas.lan` $\notin$ `agnas.lan`）；手打域名倒是能正常登录。也是气笑了。

解决方案也很简单：`rel="noreferrer"`。
```html
<a class="link-button" href="http://qbit.agnas.lan" target="_blank" rel="noopener noreferrer">qBittorrent (admin)</a>
```
:::

- yt-dlp-webui：这项目已经 Archive 了。正在寻找平替……

## 最后一块拼图叫软路由

旧轻薄本有了归宿，这是好事。但小主机还是不知道干嘛。在[《FTTR 旁路由》](./proxy-router.md)中我说过，**旁路由最大的问题在于 IPv6，且最简单的办法是双层 NAT**。为了解决这个问题，我买了块 2.5G 网卡（正好小主机有个空闲的 m.2 A-Key 位）。于是怎么折腾软路由也成了本文要讨论的问题。

既然做主路由，它承载的服务基本上也就围绕网络展开。当然也有例外：`aria2`。我的 2.5G 网止步于软路由，下游只有 1Gbps。

> 未完待续……（我打算重新刷机，配到符合我诉求了再写，咕咕咕。）
