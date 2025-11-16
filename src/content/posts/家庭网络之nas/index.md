---
title: 家庭网络之nas
description: 绿联nas4800PLUS，整理了一些问题的处理方案
published: 2025-11-16
category: 家庭网络
tags:
  - 家庭网络
pinned: false
draft: false
---

> 绿联nas4800PLUS，整理了一些问题的处理方案  
> 另外客服方面支持的十分好，回复的很快

## 写在前面

随着时间的发展，个人文件的内容也越来越多，网盘的小水管，经常性的净网活动，实在难以再忍受。  
所以再综合考虑下入手了一台绿联nas4800PLUS，最高支持**2 * 8T**的固态硬盘+**4 * 30T**的机械硬盘，还有一个**万兆**网口，一个**2.5G**网口，只要不搞视频剪辑，AI啥的，基本上能满足家庭的存储问题了。  
另外，不建议在这种成品nas上面刷机，如果要进行，请确保有足够的能力解决碰到的一些列问题，这问题只能找网上教程，官方肯定不支持

## 准备工作

1. 需要至少一个固态，用来放docker应用，可以大幅减少磁盘的读写频率

2. 需要UPS：如果不想哪天来次跳闸断电啥的直接干爆硬盘，还是准备个UPS的好，建议直接买绿联的，相对而言更加适配，稳定

## 远程访问

控制面板 > 设备链接 > 远程访问  
![image](./png-20251116085001503.png)

### UGREENlink

直接按页面提示进行配置即可，需要绑定手机号  
支持绿联官方提供域名进行内外网访问，其中外网环境支持docker应用的快捷访问（可访问docker应用挂载出来的端口）

### DDNS

动态域名解析  
总的来说不建议在这配，一般情况家庭网络的动态ip是拨号设备的，基本不是在光猫就是在路由器上，现在的设备上基本都有相关的配置界面，不需要在nas上进行重复配置

## 文件服务

OpenList
- 挂载WebDav服务  

windows
- 自带网络驱动挂载
- RaiDrive挂载  

手机端
- FloderSync
- RCX
- ES文件管理器等工具

## 应用推荐

1. 个人博客工具：WordPress、nginx

2. 智能家居平台：Home Assistant

3. 图形化Docker管理工具：Portainer

4. 电子书库：BookBrowser 和 TaleBook

5. 漫画库：<a href="/posts/家庭网络之lanraragi/">LANraragi</a>、<a href="/posts/家庭网络之komga/">Komga</a>、Kavita、Calibre

6. 导航页工具：heimdall、sun-panel、homepage

7. 笔记工具：思源笔记

8. 自动化脚本工具：qinglong

9. 内网穿透工具：frpc

10. 下载工具：qBittorrent、Transmission、Aria2、绿联下载中心

11. 流媒体工具：Plex、<a href="/posts/家庭网络之emby/">Emby</a>、Jellyfin、绿联影视中心

12. 网盘：绿联网盘工具、OpenList

## 硬盘推荐

1. NAS硬盘：希捷酷狼，希捷酷狼 Pro 系列

2. 企业盘：希捷银河 Exos 系列企业盘

3. NAS硬盘：西部数据红盘 Plus、西部数据红盘 Pro 系列

4. 企业盘：西部数据 Ultrastar 系列企业盘

5. NAS硬盘：东芝 N300、N300 Pro系列

## 问题

### 虚拟机访问宿主机不通

将虚拟机网卡修改为虚拟桥接

[虚拟机开启虚拟桥接（LinuxBridge 模式）](https://support.ugnas.com/knowledgecenter/#/detail/eyJpZCI6NTUwMiwidHlwZSI6InRhZzAwMiIsImxhbmd1YWdlIjoiemgtQ04iLCJjbGllbnRUeXBlIjoiUEMiLCJhcnRpY2xlSW5mb0lkIjo3MTksImFydGljbGVWZXJzaW9uIjoiMS4wIn0=)

![image](./绿联nas虚拟桥接.png)

‍

### 虚拟机访问宿主机docker bridge端口不通

猜测是docker bridge网桥与虚拟机网桥不通，导致无法访问  
解决方案：
- 通过lucky，nginx等应用（host部署）做一层转发
- 直接将docker应用修改为host模式

## 参考链接

> [知识中心](https://support.ugnas.com/knowledgecenter/?ori=1#/)  
> [NAS年度大篇丨家庭：影库搭建、照片、下载、网盘、玩丨一次看够 - 少数派](https://sspai.com/post/95113)
