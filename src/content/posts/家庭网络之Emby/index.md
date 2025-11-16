---
title: 家庭网络之Emby
description: 流媒体播放器
published: 2025-11-16
category: 家庭网络
tags:
  - docker-compose
  - 家庭媒体
pinned: false
draft: false
---

> 使用docker安装，并挂载视频

## 写在前面

为什么选择Emby？

Emby是一款专业的媒体服务器软件，支持跨设备流媒体播放、海报墙自动刮削、硬件解码转码等功能，配合绿联NAS可打造家庭影音中心。本文将提供**套件中心一键安装**、**Docker灵活部署**、**Docker Compose高效编排**三种方案，并详解硬件解码配置，助你解锁4K流畅播放！

## 准备工作

1. 需要一个支持docker的环境

2. 需要硬件视频解码支持（强烈推荐）  
	需确认NAS支持**Intel QuickSync**或**AMD VAAPI**核显（SSH执行 **ls /dev/dri** 检查驱动）。

## docker-compose

```yaml
version: '3'
services:
  emby:
    image: amilys/embyserver:latest # 破解版
    container_name: emby
    restart: always
    devices:
      - /dev/dri:/dev/dri # 核显直通硬解
    environment:
      - PUID=0
      - PGID=0
      - TZ=Asia/Shanghai
    ports:
      - "8096:8096"
    volumes: 
      - </path/to/config>:/config 
      - </path/to/media>:/media # 电影，动漫地址挂载
```

## 实战操作演示

参考：[# 群晖NAS观影神器Emby安装指南｜套件/Docker双方案+硬解配置](https://post.smzdm.com/p/a64o4xxz/)  
‍

### Emby后台启用硬解

![image](./png-20251116154425587.png)

## 注意事项

- **刮削失败/元数据缺失**：修改容器Hosts指向TMDB可用IP。
- **权限错误**：Docker方案需确保UID/GID与NAS用户一致。

## 参考链接

> [# EMBY入门全攻略：打造个人影视媒体库](https://zhuanlan.zhihu.com/p/629282288)  
> 小雅全家桶

## 插件

下载插件至`config/plugins`目录下（dll文件）

> bangumi：[https://github.com/kookxiang/jellyfin-plugin-bangumi](https://github.com/kookxiang/jellyfin-plugin-bangumi)
> 
> 播放平台ani：（强烈推荐，番剧在线观看，n多数据源）  
> 官方地址：https://animeko.org/  
> GitHub：[https://github.com/open-ani/ani](https://github.com/open-ani/ani)

‍
