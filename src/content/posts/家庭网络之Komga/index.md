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
image:
  url: ./png-20251116095050098.png
  alt: 文章封面
---

> 兄弟们是不是经常遇到这种情况？辛辛苦苦收集的几百G漫画散落在硬盘各个角落，想在手机平板上看还得手动传输，跨设备同步更是噩梦。  
> **Komga**，只需Docker一键部署，就能把你的CBZ/CBR/PDF漫画变成在线图书馆，手机/平板/电脑全平台秒开阅读，还能自动记录阅读进度！

## 写在前面

![image](./png-20251116095050098.png)

- Komga服务端：[gotson/komga: Media server for comics/mangas/BDs/magazines/eBooks with API and OPDS support (github.com)](https://github.com/gotson/komga)
- BangumiKomga刮削器：[chu-shen/BangumiKomga: A Metadata Provider for Komga using Bangumi (github.com)](https://github.com/chu-shen/BangumiKomga)
- ~~Tachiyomi安卓客户端：[Home | Tachiyomi](https://tachiyomi.org/)~~（被傻逼棒子版权炮干死了）
- ~~Tachiyomi的Komga插件：[Extensions | Tachiyomi](https://tachiyomi.org/extensions/)~~（被傻逼棒子版权炮干死了）
- Mihon安卓客户端：[https://github.com/mihonapp/mihon](https://github.com/mihonapp/mihon) （Tachiyomi后继者）
- Mihon的Komga插件：通过在Mihon里添加[keiyoushi插件库](https://github.com/keiyoushi/extensions)下载

### 官方演示网站

在部署前，您可能想了解一下软件功能和界面，那么您可以访问官方演示网站： [https://demo.komga.org](https://link.zhihu.com/?target=https%3A//demo.komga.org)

您可以使用以下凭据登录：

- 登录名：demo@komga.org
- 密码：komga-demo

## 准备工作

1. 安装好Docker的Linux服务器/NAS（群晖/威联通通用）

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

**第一次登录创建用户**
并将语言选择为**简体中文**，也可以在


![image](./png-20251116101716068.png)


## 注意事项

## 参考链接

目录结构

- xxx库

	- xxx漫画

		- 第一话.zip  # 不支持文件夹下直接放置图片
		- 第二话.zip

## 参考地址

> [Komga](https://komga.org/docs/introduction)  
> [Komga私人漫画库搭建和信息刮削简明教程 – 白磷茶室](https://hakur.in/747/)  
> [https://zhuanlan.zhihu.com/p/19969542158/](https://zhuanlan.zhihu.com/p/19969542158/)  
