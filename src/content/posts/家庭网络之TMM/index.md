---
title: 家庭网络之TMM
description: tinyMediaManager 刮削工具
category: 家庭网络
tags:
  - docker-compose
  - 家庭媒体
published: 2025-11-16
pinned: false
draft: false
---

> 由于Emby自带刮削器总是有个别海报无法获取的情况，所以这里选用了TMM来进行刮削以及目录整理

## 写在前面

**什么是 tinyMediaManager**

tinyMediaManager 简称 TMM 是一款用 Java/Swing 编写的媒体管理工具，能够为 Jellyfin、Emby 等媒体服务器提供元数据。

通过 TMM 可以抓取和整理影片详细信息、封面图像、演员列表、导演信息等元数据，让媒体库更加丰富、完整。

## 准备工作

准备好想要管理的电影、电视剧等媒体文件，并将其存放在一个固定的目录中，方便 TMM 进行扫描和管理。

准备以下内容：
1. 配置存储：</path/to/data>
2. 待刮削文件夹：</path/to/media>
3. TMDB 域名解析：</path/to/hosts> 

```text
127.0.0.1       localhost
::1     localhost ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
172.17.0.9      1cd69659040c

# 添加以下ip解析，当然也可以在路由器进行配置
99.86.38.69 tmdb.org  
108.159.227.3 api.tmdb.org  
65.8.243.123 files.tmdb.org  
108.159.227.37 themoviedb.org  
3.170.103.59 api.themoviedb.org  
3.163.165.124 www.themoviedb.org  
3.163.165.100 auth.themoviedb.org 
```

## docker-compose

```yaml
version: "2.1"
services:
  tinymediamanager:
    image: tinymediamanager/tinymediamanager:latest
    container_name: tmm-app-1
    environment:
      - USER_ID=0
      - GROUP_ID=0
      - ALLOW_DIRECT_VNC=true
      - LC_ALL=en_US.UTF-8 # force UTF8
      - LANG=en_US.UTF-8   # force UTF8
      - PASSWORD=<password>
      - TZ=Asia/Shanghai
    volumes:
      - </path/to/data>:/data
      - </path/to/hosts>:/etc/hosts # 配置TMDB域名解析
      - </path/to/addons>:/app/addons
      - </path/to/media>:/media # 待刮削电影，动漫等存储目录
    ports:
      - 4000:4000 # 访问端口
    restart: unless-stopped
```

## 实战操作演示

第一次启动时，会进入 TMM 设置向导。需要选择媒体类型、设置媒体目录路径、选择元数据来源等。按照向导提示逐步完成设置即可：

![image](./png-20251116160030937.png)

设置完成后 TMM 会自动扫描指定的媒体目录，识别其中媒体文件，并尝试从在线数据库中获取相应的元数据：

![image](./png-20251116160038042.png)

TMM 会根据文件标题到电影资料网站上匹配电影信息，下载电影资料及图片到本地。可以查看和编辑这些元数据，确保信息的准确性和完整性：

![image](./png-20251116160059096.png)

TMM 还可按照一定的规则批量重命名和整理媒体文件，使文件名称更加规范和统一，方便管理、查找：

![image](./png-20251116160119248.png)

## 参考链接

影视动漫刮削

## 参考地址

> [# 使用 Docker 部署 tinyMediaManager 刮削工具](https://dusays.com/807/)  
> [如何使用tinyMediaManager刮削电影和电视剧，动画，并自动下载字幕 \| 夜法之书](https://blog.17lai.site/posts/e6d40157/#tinyMediaManager-%E7%A0%B4%E8%A7%A3)
