---
title: 家庭网络之Komga
description: 私人漫画图库
published: 2025-11-16
category: 家庭网络
tags:
  - docker-compose
  - 家庭媒体
pinned: false
draft: false
---

> 兄弟们是不是经常遇到这种情况？辛辛苦苦收集的几百G漫画散落在硬盘各个角落，想在手机平板上看还得手动传输，跨设备同步更是噩梦。  
> **Komga**，只需Docker一键部署，就能把你的CBZ/CBR/PDF漫画变成在线图书馆，手机/平板/电脑全平台秒开阅读，还能自动记录阅读进度！

## 写在前面

![image](./png-20251116095050098.png)

### 官方演示网站

在部署前，您可能想了解一下软件功能和界面，那么您可以访问官方演示网站： [https://demo.komga.org](https://link.zhihu.com/?target=https%3A//demo.komga.org)

您可以使用以下凭据登录：

- 登录名：`demo@komga.org`
- 密码：`komga-demo`

## 准备工作

1. 安装好Docker的Linux服务器/NAS（群晖/威联通通用）
2. Oauth2：如果有的话，一般个人，家庭使用不建议配置

## docker-compose

```yaml
version: '3'
services:
  komga:
    container_name: komga
    image: gotson/komga:latest
    ports:
      - "10006:25600"    # 外部访问端口，注意避免端口冲突
    environment:
      - USER_ID=1000 # 避免权限问题
      - TZ=Asia/Shanghai # 可选：页面上可以修改
    volumes:
      - ./config:/config # komga 配置存放地址
      - ./comic:/comic  # 漫画存放地址挂载
    restart: unless-stopped
```

## 实战操作演示

### 漫画准备

**不支持文件夹下直接放置图片**

```text
comic/
├── xxx库/
├── xxx库/
│   ├── 单行本目录/
│   ├── xxx系列/ 
│   │   ├── xxx.zip
│   │   ├── xxx.pdf
│   │   ├── xxx.epub
│   │   ├── xxx.cbr
│   │   └── xxx.cbz
│   └── xxx系列/
└── xxx库/
```

### 第一次登录创建用户

并将语言选择为**简体中文**，也可以在登录后修改

![image](./png-20251116101716068.png)

### 创建库

- 点击侧边栏 _库_ 旁的 _+_ 图标
- 点击 浏览 按钮并选择一个包含图书的根文件夹，挂载目录 /comic 下的

![image](./png-20251116102335795.png)  
一般使用勾选**每次扫描后自动清理垃圾**，**扫描文件类型**全选，其余一般默认即可  
![image](./png-20251116102517524.png)

### 单行本目录

Komga 要求每个系列都必须在硬盘上有自己的目录。对于 _单行本漫画_ 这显得相当麻烦，因为每一本书都需要放置在专属的目录中。 可配置某一路径为单行本图书，不必创建目录。

> 如果不明白此配置含义，留空即可。

具体展示情况：单行本目录每一本书籍被认为是一个系列（只有一节）

## 浏览访问

PC端：
- http://localhost:10006 ，注意替换为服务器IP或域名

Tachiyomi：
- ~~Tachiyomi安卓客户端：[Home | Tachiyomi](https://tachiyomi.org/)~~（被傻逼棒子版权炮干死了）
- ~~Tachiyomi的Komga插件：[Extensions | Tachiyomi](https://tachiyomi.org/extensions/)~~（被傻逼棒子版权炮干死了）

Mihon：<a href="/posts/家庭网络之mihon/">家庭网络之Mihon</a>
- Mihon安卓客户端：[https://github.com/mihonapp/mihon](https://github.com/mihonapp/mihon) （Tachiyomi后继者）
- Mihon的Komga插件：通过在Mihon里添加[keiyoushi插件库](https://github.com/keiyoushi/extensions)下载

## 参考地址

> Komga服务端：[gotson/komga: Media server for comics/mangas/BDs/magazines/eBooks with API and OPDS support (github.com)](https://github.com/gotson/komga)  
> BangumiKomga刮削器：[chu-shen/BangumiKomga: A Metadata Provider for Komga using Bangumi (github.com)](https://github.com/chu-shen/BangumiKomga)  
> 官方文档：[Komga](https://komga.org/docs/introduction)  
> 其他：[# 漫画小说—刮削海报墙，见过吗？绿联NAS部署二次元刮削神器](https://post.smzdm.com/p/adz53x5p/)  
> 其他：[Komga私人漫画库搭建和信息刮削简明教程 – 白磷茶室](https://hakur.in/747/)  
> 其他：[https://zhuanlan.zhihu.com/p/19969542158/](https://zhuanlan.zhihu.com/p/19969542158/)
