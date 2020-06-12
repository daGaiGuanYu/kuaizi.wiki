Glove 是**筷子**自创的名字，其实也就是其他优秀技术里的 AOP 或者中间件，新瓶装旧酒。  
但不论叫 AOP 还是中间件，筷子都觉得不太好，“中间件”这个叫法比较形象但不够准确；“AOP”很准确，但是，，，，，，单看这三个字母，你知道啥是 AOP 吗。  
> 如果你不了解 AOP 或者中间件，不要担心，这篇会为你解答。

# 目的是：避免重复造轮子
各 handler 处理的请求虽然不同，但是很多细节却是相同的。比如：
+ 调用接口前，检查是否已登录
+ 检查当前用户是否有权限调用此接口
+ 对传入的参数进行一些预处理
+ 检查传入的参数里，是否缺少某些字段
+ 对响应的数据进行一些后续处理
+ ……

如果各个 handler 里充斥着这些重复的代码……
+ 写起来就很烦，写过的东西为什么还要写
+ 改起来更烦，一改就全要改，一不小心还会漏掉某些地方
+ 最重要的是，这样的代码，很丑陋
+ ……

# 基本操作
```javascript
const { HandleRequest, Server } = require('kuaizi')

Server.start(8080)

// 这个函数就是一个普通、平凡的 aGlove
function aGlove(fn, ctx){
  console.log('处理请求前，先打印这一行')
  const result = fn(ctx) // 让 handler 处理请求，别忘记把 ctx 交给 fn
  console.log('处理请求后，打印这一行')
  return result // 别忘记 return 响应数据
}

HandleRequest.get('/api/a', [aGlove], ctx => {
  console.log('正在处理 GET /api/a')
  return 'hello'
})
HandleRequest.post('/api/a', [aGlove], ctx => {
  console.log('正在处理 POST /api/a')
  return 'hello'
})
HandleRequest.post('/api/b', ctx => {
  console.log('正在处理 POST /api/b')
  return 'hello'
})
```
使用 postman 调用这些接口后，可以看到  
![log](https://gitee.com/dggy/picpic/raw/master/other/log.png)

##### glove 的参数
+ 第一个参数（fn）是 handler。  
如果 glove 里不调用 fn，那么这个请求就不会被 handler 处理。  
登录验证、权限认证时，常用到。  
+ 第二个参数就是 handler 的入参。  
传入 fn 前，可以对 ctx 添加一些属性、方法。

# 多个手套
比如你有 aGlove、bGlove、cGlove，可以这样：
```javascript
const { HandleRequest, Server } = require('kuaizi')

Server.start(8080)

function aGlove(fn, ctx){
  console.log('aGlove 的前置操作')
  const result = fn(ctx)
  console.log('aGlove 的后置操作')
  return result
}
function bGlove(fn, ctx){
  console.log('bGlove 的前置操作')
  const result = fn(ctx)
  console.log('bGlove 的后置操作')
  return result
}
function cGlove(fn, ctx){
  console.log('cGlove 的前置操作')
  return fn(ctx) // cGlove 没有后置操作，直接返回 fn(ctx) 就可以了
}

HandleRequest.get('/api/a', [aGlove, bGlove, cGlove], ctx => {
  console.log('正在处理 GET /api/a')
  return 'hello'
})
```
使用 postman 调用这个接口后，可以看到  
![log](https://gitee.com/dggy/picpic/raw/master/other/%E6%88%AA%E5%B1%8F2020-06-12%20%E4%B8%8B%E5%8D%882.18.22.png)

# 与 Collector 配合使用
前一章说到，handler 按一定的规则，发配到不同的文件里。  
这些被分到同一文件里的 handler 往往会有相同或相似的 url。  
另一方面，这些被分到同一文件的 handler 往往有更多相同的**前置操作**或**后置操作**。  
这时候，就可以这样：
```javascript
const { HandleRequest } = require('kuaizi')

const clct = new HandleRequest.Collector('/api/settings', [checkLogin, checkPermission])

// clct.get()
// clct.post()
// clct.put()
// clct.delete()
```

# 手套工厂
因为这是一系列介绍**筷子**的文档，AOP 方面就不再多说，这里只抛砖，引不引的出玉就随缘了。