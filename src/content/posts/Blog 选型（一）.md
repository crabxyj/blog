---
title: Blog 选型（一）
published: 2025-11-13
description: 博客搭建
pinned: false
tags:
  - 博客
category: 博客
draft: false
---
> 最近开始重新整理个人笔记，由于过去在使用过程中零碎的记录了不少信息，造成了查找困难，知识点零碎，打算重新整理一遍，顺便放在博客上进行展示，至于要不要放到公网还是个人使用就看后面情况了

经过多重考虑，有以下需求：
- 美观：颜值就是正义
- 书写方便：markdown 在线编辑必须要有，最好是可见编辑而不是预览的方式
- 方便部署：静态网站，也别整前后端数据库了，直接 nginx，或者各个平台的托管服务 github pages，cloudfire

  参考链接：[https://masle.top/posts/note/html-website-deployment-platform](https://masle.top/posts/note/html-website-deployment-platform)
## 现有平台

> 时间有限，没有全部调查对比，只重点关注：是否为静态网站以便托管，对 markdown 支持力度
### 平台提供商

> 没法搞个人主题，而且各种 vip，会员，钱包顶不住
- 博客园，csdn，简书，掘金
	csdn 对文章盗版管的不好，碰到过百度一搜五六篇甚至更多的 csdn 链接，全是同一篇文章不通作者的。另外那个关注或付费才能看的功能差评
	其他的平台没深入体验过，不做评价
- 语雀，石墨，腾讯文档，PingCode，亿方云，Confluence，Notion，联想 Filez
	更倾向于文档管理，而且是企业内的，一堆权限管理，文档共享的功能，个人用不上
	[https://baijiahao.baidu.com/s?id=1830470293802512285](https://baijiahao.baidu.com/s?id=1830470293802512285)

### 可自建，托管的独立平台

- Jekyll：是一款基于 Ruby 开发的开源静态网站生成器
- Hexo：静态博客，nodejs
- Typecho：静态博客
- hugo：静态博客，Go
- WordPress：全球 31% 网站用这个，技术、优化够就是神，正要搞建议后期定制，配置要求高，还是基于 php 的
- halo：java spring boot + 数据库，扩展方便，java 改改不要太方便，但服务器开销太大，对钱包不友好
- jekyll：一款基于 Ruby 开发的开源静态网站生成器
- vuepress：更接近文段管理
	[https://vuepress.github.io/zh/](https://vuepress.github.io/zh/)

- Astrojs：支持静态博客，包括博客、作品集、文档、落地页、SaaS、营销、电子商务等等！
	[https://www.astrojs.cn/zh-cn/getting-started/](https://www.astrojs.cn/zh-cn/getting-started/)

## 静态网站托管

> [https://masle.top/posts/note/html-website-deployment-platform](https://masle.top/posts/note/html-website-deployment-platform)

## 主题模板

> 各个博客找了不少 demo 可以参考一下

| 底层        | 名称/主题             | 官方文档                                                                                                               | 博客/Demo                                                                                     | github                                                                                     | 备注                                 |
| --------- | ----------------- | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ | ---------------------------------- |
| Astrojs   | **Mizuki 主题模板**   | [https://docs.mizuki.mysqil.com/guide/get-started/](https://docs.mizuki.mysqil.com/guide/get-started/)             | [https://mizuki.mysqil.com/](https://mizuki.mysqil.com/)                                    | [https://github.com/matsuzaka-yuki/Mizuki](https://github.com/matsuzaka-yuki/Mizuki)       | 开源，较为活跃                            |
|           | **Firefly 主题模板**  | [https://docs-firefly.cuteleaf.cn/guide/get-started](https://docs-firefly.cuteleaf.cn/guide/get-started/)          | [https://firefly.cuteleaf.cn/](https://firefly.cuteleaf.cn/)                                | [https://github.com/CuteLeaf/Firefly](https://github.com/CuteLeaf/Firefly)                 | 👍，Fuwari                          |
|           | **Fuwari 主题模板**   |                                                                                                                    | [https://fuwari.vercel.app/](https://fuwari.vercel.app/)                                    | [https://github.com/saicaca/fuwari](https://github.com/saicaca/fuwari)                     | 基于 Astro 和 Tailwind CSS 开发         |
|           | **Twilight 主题模板** | [https://docs.twilight.spr-aachen.com/guide/get-started/](https://docs.twilight.spr-aachen.com/guide/get-started/) | [twilight.spr-aachen.com](https://twilight.spr-aachen.com/)                                 | [https://github.com/Spr-Aachen/Twilight](https://github.com/Spr-Aachen/Twilight)           | 支持后台管理 cms+ github Oauth，基于 Fuwari |
|           | MumuHaha 博客       |                                                                                                                    | [https://vmss.cn/](https://vmss.cn/)                                                        | [https://github.com/mumuhaha487](https://github.com/mumuhaha487)                           | 支持md在线编辑                           |
|           | 昨日南墙 博客           |                                                                                                                    | [https://zrnql.com/](https://zrnql.com/)，[https://blog.zrnql.com/](https://blog.zrnql.com/) |                                                                                            | 嵌入视频，GitHub 存储库卡片                  |
| Hexo      |                   | [https://hexo.io/zh-cn/docs/front-matter](https://hexo.io/zh-cn/docs/front-matter)                                 |                                                                                             |                                                                                            |                                    |
| Hugo      | 莱特雷-letere        |                                                                                                                    | [https://letere-gzj.github.io/hugo-stack/](https://letere-gzj.github.io/hugo-stack/)        | [https://github.com/letere-gzj](https://github.com/letere-gzj)                             |                                    |
| typecho   | 老朱                |                                                                                                                    | [https://ilaozhu.com/](https://ilaozhu.com/)                                                | [https://github.com/ZShijun/WaterDrop](https://github.com/ZShijun/WaterDrop)               | 1.3.0                              |
| WordPress | **Kizumi 主题模板**   | [https://docs.kizumi.mysqil.com/guide/get-started/](https://docs.kizumi.mysqil.com/guide/get-started/)             |                                                                                             | [https://github.com/matsuzaka-yuki/Kizumi](https://github.com/matsuzaka-yuki/Kizumi)       | 与 **Mizuki** 风格一致，基于 Lolimoew      |
|           | **盒子萌**           |                                                                                                                    | [https://www.boxmoe.com/](https://www.boxmoe.com/)                                          |                                                                                            |                                    |
|           | **lolimeow**      | [https://www.boxmoe.com/468.html](https://www.boxmoe.com/468.html)                                                 |                                                                                             | [https://github.com/baomihuahua/lolimeow](https://github.com/baomihuahua/lolimeow)         | 属于盒子萌                              |
|           | **boxmoe-dove**   | [https://www.boxmoe.com/431.html](https://www.boxmoe.com/431.html)                                                 |                                                                                             | [https://github.com/baomihuahua/boxmoe-dove-](https://github.com/baomihuahua/boxmoe-dove-) | 属于盒子萌                              |
## 总结

好吧，罗里吧嗦一大堆，到处找找看看眼花缭乱，最后总结一下：
- 好看
- 可托管，例如：github pages
综上所述：
	选择主体使用 `Mizuki 主题模板`​，图片壁纸按 `Firefly 主题模板` ​进行修改
	前者维护力度更大，当天提了个小 bug，晚上就修复了，虽然就是改个排序的问题，一句 sort 命令的事情
	当然如果以后碰到更好看的，可以直接换，毕竟写的是 markdown 文档，导入导出总是方便的
本地文档书写：
	说白了就是写 markdown 文件，不讲究的话直接拿记事本都行
	我这推荐 `思源笔记`​，本地部署方便，不用考虑网络问题，其中还有个 `发布插件` 非常棒，就是不支持 Astrojs，不过记得做个网盘同步功能，避免本地数据一次性全没了
	一般情况可以直接导出再用 git 推送，配合 Github Actions 可以完成自动化编译部署。
	现在是二班情况，我直接找到 github 插件源码，对其进行了一点点修改，增加了 Astrojs 选项，调整发布目录地址还有 frontmatter（前置元数据），其中 `title`​ ​和 `description`​ ​是必须的。在配合 GitHub Actions 可以实现一键发布（图片功能没做，建议使用思源本身有 PicGo 插件，还可以避免框架 `Rss` ​功能问题），有需要可以 Email

‍
