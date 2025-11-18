---
title: 思源笔记
description: 是一款隐私优先的个人知识管理系统，支持细粒度块级引用和 Markdown 所见即所得
category: 应用部署
tags:
  - docker-compose
  - 功能软件
published: 2025-11-18
pinned: false
draft: false
image: ./png-20251117161601067.png
---

![image](./png-20251117125758365.png)

> 由于语雀平台限制，不少功能需要付费才能使用，进而转向可自建，添加第三方插件的思源笔记平台

## 写在前面

**什么是 思源笔记 ？**

> ​思源笔记是一款隐私优先的个人知识管理系统，支持细粒度块级引用和 Markdown 所见即所得。  
> 部署后支持浏览器访问。注意：官方手机客户端需要付费才能使用，手机端只能用浏览器访问

## 准备工作

1. 一个能运行docker镜像的环境即可
2. 本地挂载目录准备

```text
docker/
└──siyuan/
    └── workspace/ # 本地存储
```

## 部署过程

### docker-compose

```yaml
version: "3.9"
services:
  siyuan:
    container_name: siyuan-app-1
    image: b3log/siyuan:latest
    ports:
      - 6806:6806
    volumes:
      - ./siyuan/workspace:/siyuan/workspace
    restart: unless-stopped
    environment:
      - TZ=Asia/Shanghai
    command:
      - "--workspace=/siyuan/workspace" # 指定工作空间
      - "--accessAuthCode=xxxxxxx"  # 默认授权密码
      - "--lang=zh_CN" # 可选，登录后可在 Settings > Appearance > Language 修改
```

## 注意事项

- 思源笔记本地存储的是`.ys`自有格式文件。导出只能在页面上进行  
- 另外不知道是不是错觉，感觉偶尔会卡，不知道是不是网络的问题
- 请注意保存好密码，这只能重启才能修改

## 参考文档

> **官方文档**  
> [思源笔记 - 隐私优先的个人知识管理系统，支持 Markdown 排版、块级引用和双向链接](https://b3log.org/siyuan/)
> 
> **思源笔记用户指南**  
> 地址：[https://siyuannote.com/article/1724452258](https://siyuannote.com/about)
> 
> **思源笔记 docker 安装**  
> 地址：[https://kichik.com/2020/06/19/stateless-password-manager-usability/](https://gitee.com/siyuan-note/siyuan#docker-%E9%83%A8%E7%BD%B2)
> 
> **插件**  
> 地址：[https://blog.csdn.net/csdn122345/article/details/149112377](https://blog.csdn.net/csdn122345/article/details/149112377)  
> 发布插件：[https://github.com/terwer/siyuan-plugin-publisher](https://github.com/terwer/siyuan-plugin-publisher)>  
> 二次开发：[https://gitea.150462.xyz:10001/crabxyj/siyuan-plugin-publisher-test](https://gitea.150462.xyz:10001/crabxyj/siyuan-plugin-publisher-test)

## 下载

请通过页面上方网盘下载  

**自定义插件**  
支持发布Astrojs框架到github，gitea平台，仅测试了文字上传方式，文件夹（带图片）的未测试，建议使用图床，原插件功能太多不太好修改  
下载后解压放到`./siyuan/workspace/data/plugins`目录下

```text
crabxyj的分享/
└──思源笔记/
    └── siyuan-plugin-publisher-1.38.2-20251107144138-p0xyj3b.zip
```
