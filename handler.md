# Handler

**筷子**从许多优秀的框架中窃取了许多概念，handler 就是其中之一，**处理一个 http 请求的函数（或者方法）就可以叫做 handler**。<br />**筷子**里的 handler 的返回值，会以 json 格式返回给前端。
<a name="IRc3I"></a>
# 处理特定方法、特定路径的请求
比如，处理一个方法为 `post`，路径为 `/api/user`的请求（可以使用 [postman](https://www.postman.com/) 模拟 post 请求）：
```javascript
const { HandleRequest, Server } = require('kuaizi')

Server.start(8080)

HandleRequest.post('/api/user', ctx => {
  return '你好想在试图增加一个用户，我现在假装你添加成功了。'
})
```
<a name="KbxmO"></a>
# 获取请求里的数据
http 请求可以传很多种格式的数据，目前最常用的两种就是**query参数**和**json数据**。<br />假设有这样一个请求：<br />![](https://cdn.nlark.com/yuque/0/2020/png/175283/1591931593076-36dbfc6f-d6c4-43e8-841c-f4645827d827.png#align=left&display=inline&height=207&margin=%5Bobject%20Object%5D&originHeight=207&originWidth=662&size=0&status=done&style=none&width=662)<br />如果你想取出请求里的数据，可以这样：
```javascript
const { HandleRequest, Server } = require('kuaizi')

Server.start(8080)

HandleRequest.post('/api/user', async ctx => {
  const query = ctx.getQuery()
  const data = await ctx.getJson()

  console.log(query)
  console.log(data)

  return {
    query, data
  }
})
```
<a name="f4X6T"></a>
# 自定义响应格式
有些特殊情况，我们不想（或不能）以 json 格式来响应数据，这时候，可以这样：
```javascript
const { HandleRequest, Server } = require('kuaizi')

Server.start(8080)

HandleRequest.get('/', ctx => {
  const serverResponse = ctx.res // 从请求上下文中，拿出响应对象
  serverResponse.write('hell') // 写入 hell
  serverResponse.write('o') // 写入 o
  serverResponse.end() // 标记响应完成～
})
```
其中 `ctx.res` 是 node 中 [Http 模块下的 ServerResponse 对象](https://nodejs.org/dist/latest-v12.x/docs/api/http.html#http_class_http_serverresponse)，具体用法请参考 [node 的文档](https://nodejs.org/dist/latest-v12.x/docs/api/documentation.html)。<br />相应的，`ctx.req` 是 [Http.IncomingMessage](https://nodejs.org/dist/latest-v12.x/docs/api/http.html#http_class_http_incomingmessage) 对象，在处理**上传文件**等特殊的请求时，可以使用。
