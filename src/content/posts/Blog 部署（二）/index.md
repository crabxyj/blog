---
title: Blog 部署（二）
description: blog一键发布
published: 2025-11-14
category: 博客
tags:
  - 博客
  - git
  - CICD
pinned: false
draft: false
---

上一篇：<a href="/posts/blog 选型（一）/">Blog 选型（一）</a>

## 基础配置修改

文档：[站点配置说明 \| Mizuki主题官方文档](https://docs.mizuki.mysqil.com/config/site-config/)  
基本改改图片，改改名称，改改菜单啥的，建议不要过多修改，这只是一个主题。以后要看到好的也可以更换

### **友链**

头部卡片
- 路径：src/pages/friends.astro
- 在items列表下添加友链信息  
文档内容
- 路径：src/content/spec/friends.md

### 我的

文档内容
- 路径：src/content/spec/about.md

### 头部标签

路径：src/components/Navbar.astro
- 关掉布局切换按钮  
​`<LayoutSwitchButton client:only="svelte" currentLayout={siteConfig.postListLayout.defaultMode}></LayoutSwitchButton>`
- 关闭壁纸切换按钮  
​`<WallpaperSwitch client:only="svelte"></WallpaperSwitch>`

### 草稿

开发环境`pnpm dev`​，文章属性`draft = true`默认不生效  
如需生效请创建/修改`.env`文件

```env
PROD=true
```

## 一键发布

实现目标：在笔记工具内可以一键发布至gitea，github等平台

### 思源笔记：siyuan-plugin-publisher

使用`思源笔记`的发布插件`siyuan-plugin-publisher`实现，经过尝试，不支持astrojs类型的blog发布，虽然花了一些时间修改了插件，支持发布到github与gitea两个平台，但对插件整体不够了解，实在有点复杂

### obsidian：obsidian-static-site-export

其中原第三方插件`obsidian-static-site-export`，作者是能满足我的需求的，可是由于使用js模拟git的方式实现：`isomorphic-git`，导致不同平台（win10，小米13）上兼容性有点问题：
- Error http 401：解决方案
	- 去除代理：corsProxy: "https://cors.isomorphic-git.org"
	- 添加：

```json
headers: {
    'accept': 'application/json',  
    'Content-Type': 'application/json',  
    'Authorization': `token xxxxxx`  
}  
```

- NoRefspecConfiguredError

```text
Could not find a fetch refspec for remote "{ remote }".\nMake sure the config file has an entry like the following:\n[remote "{ remote }"]\nfetch = +refs/heads/_:refs/remotes/origin/_
```

	通过多次测试，发现是git.clone命令失败，导致本地没有记录，自然无法push

### obsidian 自定义插件

在有前面对接Api的经验开发十分方便。需要注意一点，由于blog框架限制，所有文件归属于同一目录下，请在写blog时避免文件名重名，blog内title属性不受影响。  
<a href="/posts/obsidian 插件开发/">obsidian 插件开发</a>

## nginx

具体部署步骤参考：<a href="/posts/nginx/">nginx</a>

**default.conf**

```nginx
server {
    listen       80;
    listen  [::]:80;
    server_name  localhost;

    location / {
        root   /usr/share/nginx/html;
	    index index.html index.htm;
        try_files $uri $uri/ =404; # 尝试寻找页面，尝试在末尾加“/”，未找到跳转404
    }

	# 指定astrojs 404 页面，不使用nginx默认404
    error_page 404 /404.html;
        location = /404.html {
        root /usr/share/nginx/html;
        internal;
    }
}
```

如果出现以下情况请检查以上配置是否正确  
pnpm run dev：访问任意不存在页面，程序显示自定义的astro 404页面  
![image](./png-20251115234643344.png)  
nginx 部署：访问任意不存在页面，程序显示nginx默认404页面  
![image](./png-20251115234643352.png)

## Gitea Action

> 与Github Actions基本一致，具体操作参考[[Gitea#Gitea Actions（工作流）]]

修改部署方式，暂时使用本地化nginx部署，github国内访问不太稳定  
其他的都还好，就最后的上传，并执行的action不太好找，陆陆续续尝试了20+才找到这个能满足需求的，日后有机会一定要整理一套能满足基本的部署需求的：发布到nginx，docker，docker-compose，k3s，aliyun ecs等

### workflows

**配置流水线密钥**  
进入git仓库，设置，流水线，密钥  
配置密钥
- USER_HOST：nginx所在服务器地址
- USER_NAME：服务器用户
- USER_PASS：用户密码

**添加流水线文件文件**  
文件路径：`.gitea/workflows/main.yml`

```yaml
name: Deploy to Nginx

on:
  # 每次推送到 `main` 分支时触发这个"工作流程"
  # 如果你使用了别的分支名，请按需将 `main` 替换成你的分支名
  push:
    branches: [ main ]
  # 允许你在 GitHub 上的 Actions 标签中手动触发此"工作流程"
  workflow_dispatch:

# 需要写入权限来推送到pages分支
permissions:
  contents: write

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout your repository using git
        uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
		  # 网络问题，官方镜像链接超时，taobao镜像缺配置，更改为华为镜像
          registry-url: 'https://repo.huaweicloud.com/repository/npm/'
      
      - name: Setup pnpm
        uses: pnpm/action-setup@v4
        with:
          version: 9.14.4
          run_install: false

      - name: Install dependencies
        run: pnpm install --no-frozen-lockfile
      
      - name: Build site
        run: pnpm run build
		# 目标服务器仅有tar
      - name: tar
        run: |
          tar -czvf dist.tar.gz dist
		# 用过 sftp 上传，并在上传后执行命令
      - name: Deploy
        uses: lycpan233/ssh-deploy-nodejs@v1.0.0
        with:
          host: ${{ secrets.USER_HOST }}
          username: ${{ secrets.USER_NAME }}
          password: ${{ secrets.USER_PASS }}
          source: "dist.tar.gz"
		  # 不清楚 绿联nas 系统为啥这么设计，sftp上传目录 对应到的是共享文件夹目录，不是用户目录
          destination: "/docker/nginx/html/dist.tar.gz"
		  # 用户目录
          workdir: "/volume2/docker/nginx/html"
		  # 用户权限不够，需要 sudo 一下
          scripts: |
            pwd
            echo "${{ secrets.USER_PASS }}" | sudo -S rm -rf dist/*
            echo "${{ secrets.USER_PASS }}" | sudo -S tar -xzvf dist.tar.gz -C .
```

## 注意事项

- 写markdown的时候，文件夹，文件需要**全小写**，不然内链无法正常访问

## 总结

经过多日的幸苦测试，终于可以愉快的玩耍了，写好blog文章，点击obsidian左侧发布icon，一键发布，等待一会（git仓库构建部署），一般几分钟，刷新blog页面，就能看到新的文章了。

## 参考链接

> 思源笔记 插件：[GitHub - terwer/siyuan-plugin-publisher: ✈️ Publish articles from siyuan-note to platforms such as Yuque, etc.Free and open source. 将思源笔记的文章发布到语雀等平台，开源免费。](https://github.com/terwer/siyuan-plugin-publisher)  
> obsidian 插件：[GitHub - yy4382/obsidian-static-site-export: Export specific notes to general md for static site generation, such as Hexo, Hugo, or Astro](https://github.com/yy4382/obsidian-static-site-export)  
> isomorphic-git：[isomorphic-git](https://github.com/isomorphic-git/isomorphic-git)  
> isomorphic-git：[Error Codes · isomorphic-git](https://isomorphic-git.org/docs/en/0.77.0/errors)
