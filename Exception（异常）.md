筷子定义里两个异常：
+ Bug：建议用来表示“代码错误”、“业务设计错误”
+ NBug：建议用来表示“用户的误操作”，比如表单字段未完整、品名重复、没有操作权限……

# 抛出一个 Bug
筷子会捕获异常，你只需要在需要的地方，抛出异常就可以了：

```javascript
const { Server, HandleRequest, Exception } = require('kuaizi')

Server.start(8080)

HandleRequest.get('/', ctx => {
  someMethod()
  console.log('这是执行不到的代码')
  return '这里也不会返回，因为根本也执行不到这里'
})

function someMethod(){
  throw new Exception.Bug('这是返回给用户看的错误信息', 666, '这里记录bug信息')
}
```
postman 请求的结果截图：  
![结果](https://gitee.com/dggy/picpic/raw/master/other/bug.png)

日志：
```bash
2020-06-17T03:48:32.675Z started on 8080
2020-06-17T03:48:32.679Z 收集到路由：GET /
2020-06-17T03:48:34.793Z 收到请求 GET /
2020-06-17T03:48:34.793Z Bug [Error]: 这是返回给用户看的错误信息
    at someMethod (/Users/weixianfa/workspace/mine/kuaizi/test/exception/bug/index.js:12:9)
    at /Users/weixianfa/workspace/mine/kuaizi/test/exception/bug/index.js:6:3
    at Server.handle (/Users/weixianfa/workspace/mine/kuaizi/test/node_modules/kuaizi/src/server/index.js:26:35)
    at Server.emit (events.js:311:20)
    at parserOnIncoming (_http_server.js:784:12)
    at HTTPParser.parserOnHeadersComplete (_http_common.js:119:17) {
  code: 666,
  log: '这里记录bug信息'
}
2020-06-17T03:48:34.799Z 响应：
2020-06-17T03:48:34.799Z {"code":666,"msg":"这是返回给用户看的错误信息"}
```
Exception.Bug 的第二三个参数可以不写（比如 ```new Bug('随便一个小 bug')```）。

# NBug
有时候，我们可以利用“异常可以立即中断程序的执行”的特性，省去很多错误处理的代码。  
> 比如 A 函数调用 B 函数，B 调用 C  
> 结果 C 发现有哪里不对。如果没有抛出异常机制，你可能需要在 C 里把异常信息返回给 B。B 需要判断 C 返回的结果：是正确的结果，还是一个异常，如果是正常的结果，程序继续执行，否则把错误返回给 A。A 再检查 B 的结果是正常的结果，还是一个异常，如果是异常怎么怎么样，如果正常怎么怎么样……  
> 调用链很长时，就相当麻烦了！但是有了抛出异常的机制，中间的很多“判断是不是一个正常结果”的步骤都可以省去了

比如，新建一个商品、把数据存到数据库时，发现商品名重复了。  
这时候，应该立即中断程序的执行，并且把类似“商品名重复”的信息反馈给用户。  
但这并不是一个程序的 bug，不需要记录调用栈，也没什么错误信息要记的。  
于是，可以使用 NBug（not a bug）：
```javascript
const { Server, HandleRequest, Exception } = require('kuaizi')

Server.start(8080)

HandleRequest.get('/', ctx => {
  someMethod()
  console.log('这是执行不到的代码')
  return '这里也不会返回，因为根本也执行不到这里'
})

function someMethod(){
  throw new Exception.NBug('这是返回给用户看的错误信息', 886)
}
```
postman 请求的结果截图：  
![结果](https://gitee.com/dggy/picpic/raw/master/other/n-bug.png)

日志：
```bash
2020-06-17T04:22:18.015Z started on 8080
2020-06-17T04:22:18.020Z 收集到路由：GET /
2020-06-17T04:22:20.667Z 收到请求 GET /
2020-06-17T04:22:20.668Z 响应：
2020-06-17T04:22:20.668Z {"code":886,"msg":"这是返回给用户看的错误信息"}
```
