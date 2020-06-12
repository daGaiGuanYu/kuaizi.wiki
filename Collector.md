# Collector
大部分情况下，一个后端程序要处理很多接口，如果把所有的 handler 都写在一个 ```.js``` 文件里，那几乎是不可以想象的。  
把 handler 按一定的规则分别放在多个文件里，几乎是必要的。  
比如，可以把查看商品、新增商品、更新商品、删除商品的 api 放在一个文件里：
``` javascript
// goods.js
const { HandleRequest } = require('kuaizi')

// 获取所有商品
HandleRequest.get('/api/goods', ctx => {
  const goodsList = 通过某种方法获取所有商品()
  return goodsList
})
function 通过某种方法获取所有商品(){
  return [] // 就返回一个空数组吧，我们现在也没数据
}

// 新建商品
HandleRequest.post('/api/goods', async ctx => {
  const data = await ctx.getJson()
  // 以某种方法把 data 存起来
  return data
})

// 编辑商品
HandleRequest.put('/api/goods', async ctx => {
  const data = await ctx.getJson()
  // 以某种方法更新数据
  return data
})

// 删除商品
HandleRequest.delete('/api/goods', async ctx => {
  const data = await ctx.getJson()
  // 以某种方式删除数据
  return data
})

// 另一个不知道干啥的请求，注意这里的 url 比之前的 handler 多了一个 hello
HandleRequest.get('/api/goods/hello', async ctx => {
  const data = await ctx.getJson()
  // 不知道要干些什么事
  return data
})
```
```javascript
// index.js
const { Server } = require('kuaizi')

Server.start(8080)

require('./goods')
```
可以看到，我们写了很多遍 ```'/api/goods'``` 这是不可以忍受的，有了 Collector，情况会变得好很多。
# 一样的 url
```javascript
// goods.js
const { HandleRequest } = require('kuaizi')

const clct = new HandleRequest.Collector('/api/goods')

// 获取所有商品
clct.get( ctx => {
  const goodsList = 通过某种方法获取所有商品()
  return goodsList
})
function 通过某种方法获取所有商品(){
  return [] // 就返回一个空数组吧，我们现在也没数据
}

// 新建商品
clct.post( async ctx => {
  const data = await ctx.getJson()
  // 以某种方法把 data 存起来
  return data
})

// 编辑商品
clct.put( async ctx => {
  const data = await ctx.getJson()
  // 以某种方法更新数据
  return data
})

// 删除商品
clct.delete( async ctx => {
  const data = await ctx.getJson()
  // 以某种方式删除数据
  return data
})

// 另一个不知道干啥的请求，注意这里的 url 只需要写一个 '/hello'
clct.get('/hello', async ctx => {
  const data = await ctx.getJson()
  // 不知道要干些什么事
  return data
})
```
```javascript
// index.js
const { Server } = require('kuaizi')

Server.start(8080)

require('./goods')
```
只需要 new 一个 Collector，然后通过这个 Collector 实例添加 handler 就可以了。  
需要注意的是，像上面例子中的最后一个 handler，比其他 handler 多出一段。  
这时候，只需要把多出的一部分写在原先的位置（如上例），就可以了。

# 一样的手套
Collector 的另一个功能就是给它下面的 handler 带手套了。  
那么得先介绍一下手套了。