# handler
**筷子**从许多优秀的框架中窃取了许多概念，handler 就是其中之一，**处理一个 http 请求的函数（或者方法）就可以叫做 handler**。

**筷子**里的 handler 的返回值，会以 json 格式返回给前端。

### 处理特定方法、特定路径的请求
比如，处理一个方法为```post```，路径为```/api/user```的请求：
> 可以使用 [postman](https://www.postman.com/) 模拟 post 请求。

```javascript
const { HandleRequest, Server } = require('kuaizi')

Server.start(8080)

HandleRequest.post('/api/user', ctx => {
  return '你好想在试图增加一个用户，我现在假装你添加成功了。'
})
```

### 获取请求里的数据
http 请求可以传很多种格式的数据，目前最常用的两种就是**query参数**和**json数据**。  
假设有这样一个请求：
![post-user-data](https://gitee.com/dggy/picpic/raw/master/other/post-user-data.png)

如果你想取出请求里的数据，可以这样：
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