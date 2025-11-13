---
title: Typescript Fetch
description: 在Typescript中使用fetch访问gitea RESTFul Api
published: 2025-11-13
category: typescript
tags:
  - typescript
  - gitea
  - RESTFul
pinned: false
draft: false
---

> 惨痛教训：用了第三方包，只有方法没有备注，导致请求调用可行，但返回值 body 解析不了，在底层已经被读取过一次（没备注），导致所有查询请求全部挂了
>
> 最后还是换回官方自带的 fetch，比 axios 简洁不少
>
> 吐槽一点：前端为啥要用 python 写打包脚本，还是 python2，python3 混用的，对其他人来说太辛酸了，改代码一小时，配编译环境起步要一天，没有配工作流的真心累

## 示例：

```typescript
// 简单封装
private async send(method,path,body?): Promise<any>{
	// 可以手动加 query 参数 ?aaa=111&bbb=123	
	let url = "http://localhost:8080/api/v1/" + path
	// 认证 token
	let token string = "xxxxx"
	// 请求体，一般 json 格式用的较多
	let body any = {} 
	
	try{
		const res = await fetch(url,{
			// GET，POST，DELETE，PUT，PATCH
			// 一般用的比较多：GET 查询数据，POST 更新（创建，更新，修改，删除）
		    // RESTFUL API：GET 查询，POST 创建，PUT 更新，PATCH 部分更新，DELETE：删除
			method: method,
		    headers: { 
			  // 指定 response body 解析方式
		      'accept': 'application/json', 
			  // 指定请求发送时 body 格式
		      'Content-Type': 'application/json',
			  // 常见 token 认证方式，也可以考虑向请求头部添加 jwt token 等
		      'Authorization': `token `+ token 
		    },
			// GET 请求请勿携带
			// 请务必按 'Content-Type' 指定类型进行序列化，不然可能出现 [object Object]
			body: JSON.stringify(body)
		})
		// 状态码处理
		if (res.status === 404){
			// 可考虑抛出异常
			// 建议非网络问题，类似状态码这样的完全可以在逻辑上进行处理，返回特定值，异常代码等，类似 golang 的异常返回方式
			// throw new Error("send error")
			// 404 为未找到对象，可返回空对象，由调用方进行判断处理
			return {}
		}
		// 这里为了方便就只返回了 body 内容（json格式）
		// 注意 body 为流数据，只能读取一次
		return res.json()
	} catch (e) {
		// 异常处理
		console.log(`send error =>`, e)
     	return {}
    }
}

// 返回值已经是 json 格式 直接用就行，示例：res.content，res.content?.name
const res = await this.send("GET","path")
console.log(res)


const res2 = await this.send("POST","path",{
	content: "xxx"
})
console.log(res2)
```

‍

‍

## 常见的 HTTP Content-Type

HTTP Content-Type 通常根据不同的数据类型进行分类。以下是一些常见的类型：

|**类型**|**Content-Type**|**描述**|
| --| ------| ----------------------------------------------------|
|**文本类型（text）**|​`text/plain`|表示纯文本内容，没有任何格式。比如，纯文本文件。|
||​`text/html`|表示 HTML 格式的文本，是浏览器显示网页的主要格式。|
||​`text/css`|表示 CSS 样式表，用于定义网页的样式和布局。|
||​`text/javascript`|表示 JavaScript 代码，是网页中常用的脚本语言。|
|**应用类型（application）**|​`application/json`|表示 JSON 数据格式，常用于 API 数据交换。|
||​`application/xml`|表示 XML 数据格式，也用于数据交换和配置文件。|
||​`application/x-www-form-urlencoded`|表示表单数据，通常在表单提交时使用。|
||​`application/octet-stream`|表示任意的二进制数据流，用于下载文件。|
||​`application/pdf`|表示 PDF 文档。|
||​`application/zip`|表示压缩文件格式，如 ZIP 文件。|
|**图像类型（image）**|​`image/jpeg`|表示 JPEG 格式的图片。|
||​`image/png`|表示 PNG 格式的图片。|
||​`image/gif`|表示 GIF 格式的图片。|
||​`image/svg+xml`|表示 SVG 矢量图。|
|**音视频类型（audio/video）**|​`audio/mpeg`|表示 MP3 音频文件。|
||​`audio/ogg`|表示 OGG 格式音频文件。|
||​`video/mp4`|表示 MP4 格式视频文件。|
||​`video/webm`|表示 WebM 格式视频文件。|
|**多部分类型（multipart）**|​`multipart/form-data`|用于表单文件上传，表单中的文件和其他字段一起传输。|
||​`multipart/byteranges`|用于表示部分请求的数据范围。|
||​`multipart/mixed`|用于发送多种不同类型的数据。|

‍

## RESTful api

RESTful API 是一种基于 HTTP 协议的 API 设计风格，遵循 REST (Representational State Transfer) 架构原则。

### 基本原则

- 无状态性：每个请求应包含处理所需的所有信息
- 资源导向：API 围绕资源而非动作设计
- 统一接口：使用标准的 HTTP 方法 (GET, POST, PUT, DELETE 等)
- 可缓存性：响应应明确表明是否可缓存
- 分层系统：客户端无需知道是否直接连接到最终服务器

### 资源命名规范

- URL 结构  
  https://api.example.com/v1/resources/{id}/sub-resources
- 命名规则

  - 使用名词复数形式表示资源集合：/users 而不是 /getUsers
  - 使用小写字母和连字符(-)：/user-roles 而不是 /userRoles
  - 避免在 URL 中使用动词：

    - 错误示例：/getUserById
    - 正确示例：/users/{id}

### HTTP 方法使用

|方法|描述|幂等性|示例|
| ---------| ------------------| --------| --------------------|
|GET|获取资源|是|GET  /users|
|POST|创建资源|否|POST /users|
|PUT|完整更新资源|是|PUT /users/{id}|
|PATCH|部分更新资源|否|PATCH /users/{id}|
|DELETE|删除资源|是|DELETE /users/{id}|
|HEAD|获取资源元数据|是|HEAD /users|
|OPTIONS|获取可用操作方法|是|OPTIONS /users|

‍

‍
