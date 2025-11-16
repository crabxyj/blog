---
title: 家庭网络之公网访问
description: 公网访问，内网穿透
published: 2025-11-15
category: 家庭网络
tags:
  - 家庭网络
  - 内网穿透
pinned: false
draft: false
---

> 通过公网访问家庭内设备，应用

## 写在前面

当家庭内有了监控，软路由，智能家居，nas等长期运行的设备，那么在外访问以及管理就是必不可少的了。

## 准备工作

需要准备一个域名：<a href="/posts/域名申请/">域名申请</a>
- 没有也是可以访问，但配置会更麻烦，应用面更狭窄，许多功能需要域名才能实现。  
需要准备一个路由器
- 如果光猫有路由功能，也可以省略。

## 公网IP

在国内，不管是移动，电信还是联通，找上门安装宽带师傅进行申请。ipv4不好说，但ipv6是肯定有的。

1. 拨号设备  
	申请之后，需要注意一件事，你是怎么拨号的
	- 光猫拨号：那公网ip对应的就是光猫
	- 光猫桥接，路由器拨号：那公网ip就是路由器
2. 路由转发
	- 光猫：基本需要找师傅要超管账号密码（密码是临时的有时间限制），页面访问类似192.168.1.1（光猫背后基本有写），登录后找找看路由转发之类的，进行配置，找不到的话找师傅进行操作，示例：移动光猫
		- 账号：CMCCAdmin
		- 密码：CMCCAdminV7Xk8Y!8 有时效的
		- 配置开启Upnp，配置NAT，转发（外部端口就是指公网ipv4的端口）  
		![image](./光猫设置.png)
	- 路由：页面配置，网上教程非常多，也可以咨询路由器官方客服

## 内网穿透 FRP

参考链接

> [内网穿透大横评！一次性测评7个Frp！樱花？星空？Open？乐青？花生壳？...\_哔哩哔哩\_bilibili](https://www.bilibili.com/video/BV1JV4y1r7ux)  
> [GitHub - stilleshan/frpc: 基于原版 frp 内网穿透客户端 frpc 的一键安装卸载脚本和 docker 镜像.支持群晖NAS,Linux 服务器和 docker 等多种环境安装部署.](https://github.com/stilleshan/frpc)  
> [远程访问NAS必备！比官方更好用的内网穿透方案](https://www.51cto.com/article/822952.html)

### Sakura

> 官方地址：[https://www.natfrp.com/tunnel/](https://www.natfrp.com/tunnel/)  
> 教程：[SakuraFrp樱花内网穿透，让你的网站暴露在互联网\_哔哩哔哩\_bilibili](https://www.bilibili.com/video/BV1KF411m7Z7)

适合新手  
有出现付费节点卡掉线的情况
- 带宽：10Mpbs
- 流量：5G，每日签到会有送
- 隧道：2条，可添加访问密码
- 需要实名认证
- http隧道：需要已备案域名
- 有官方提供的客户端，操作简单

### frp0

> 官方地址： [https://frp0.top/client/dashboard](https://frp0.top/client/dashboard)  
> 教程：[零点FRP官方的个人空间-零点FRP官方个人主页-哔哩哔哩视频](https://space.bilibili.com/453978440)

 新出的，不是很靠谱，问题挺多
 - 流量：每日签到会有送
 - 实名认证
 - ￥9.9 一年特惠线路：不支持http/https
 - 提供免费二级域名

### LoCyanFrp

> 官方地址：[https://www.locyanfrp.cn/](https://www.locyanfrp.cn/)

- 带宽：10Mpbs
- 流量：不限制
- 隧道：不限制
- 实名认证（￥1.2）
- 有香港免备案节点

### natapp

> 官方地址：[NATAPP-内网穿透 基于ngrok的国内高速内网映射工具](https://natapp.cn/)

- 免费节点：1
- 隧道：1
- 提供免费二级域名

### CloudFlare Tunnels

> 官方地址：[Cloudflare Dashboard \| Manage Your Account](https://dash.cloudflare.com/)

免费

### 绿联nas

> UGREENlink：[[家庭网络之nas#UGREENlink]]

### 节点小宝

> 官方地址：[节点小宝](https://yc.iepose.com/jdxb_console/services)  
> 参考：[NAS用户：逗笑我了，5GB流量的节点小宝可以干啥？](https://baijiahao.baidu.com/s?id=1832829976497173451)

备份相册，看emby**免流量** 需要开vpn  
缺点每次退出登录后vpn端口都在变，只能用网页的方便点

### 贝锐花生壳

> 官方地址：[花生壳客户端官方下载 - 贝锐花生壳官网](https://hsk.oray.com/download/)

除了贵，没啥明显缺点

## P2P

直接打洞  
EasyTier 等

## 自建服务器

ECS等云服务器  
自建ftp server / nps server，中转nat打洞等

## 注意事项

建议走两种方案：主公网IP，备用nas UGREENlink
