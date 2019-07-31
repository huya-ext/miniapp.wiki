### hyExt.requestEbs

> - 使用代理调用小程序后台接口
> - 需要用户授权使用
> - 后台接口需要支持[CORS](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Access_control_CORS)
> - 代理服务会在请求头部(http header)加上`authorization <token>`头，小程序后台服务可以根据这个头校验当前请求是否从虎牙小程序平台发出，并且可解密获取更多[信息](https://github.com/huya-ext/miniapp/wiki/hyExt.requestEbs#authorization-%E8%A7%A3%E5%AF%86)
> - since 1.1.0
> - since 1.3.0 已废弃，请使用[hyExt.request()](./hyExt.request)接口

#### authorization 解密

按照[统一鉴权说明](https://github.com/huya-ext/miniapp/wiki/%E7%BB%9F%E4%B8%80%E9%89%B4%E6%9D%83%E8%AF%B4%E6%98%8E)解密对应的鉴权token（即JWT token）

解密后payload内容：

| 参数名称            | 类型   |  备注                                       |
| --------------- | ---- | -------------------- | 
| iat      | number  | token生成时间戳（秒）             |
| exp      | number  | 过期时间戳（秒）              |
| appId      | string  | 小程序开发者appid              |
| extId      | string  | 小程序uuid              |
| creator      | string  | 创建者（token生成方：SYS平台，DEV开发者）             |
| role      | string  | 用户身份：U用户，P主播             |
| profileId      | string  | 主播unionId              |
| roomId      | string  | 主播房间号             |
| userId      | string  | 用户unionId              |

#### 例子

```javascript
hyExt.requestEbs({
  header: { 'x-header': 'foo' },
  host: 'ebs.com',
  port: 80,
  path: '/path/to/service',
  httpMethod: 'POST',
  param: { 'a': 'b', 'c': 'd' }
}).then(({ res, msg, ebsResponse: { entity, statusCode, header } }) => {
  hyExt.logger.info('调用成功', entity, statusCode, header)
}).catch(err => {
  hyExt.logger.warn('调用失败', err)
})
```

#### 参数

| 参数 | 类型 | 备注 |
| - | - | - |
| options | Object | 请求参数 |

请求参数的结构为：

| 字段 | 类型 | 备注 |
| - | - | - |
| header | Object | HTTP头 |
| host | String | 小程序后台主机名 |
| port | Number | 小程序后台端口号 |
| path | String | 小程序后台服务路径 |
| httpMethod | String | HTTP方法(支持GET，POST[[注1]](#tips1)，PUT，DELETE) |
| param | Object | 参数[[注2]](#tips2) |

<span id="tips1">注1：POST形式目前仅允许使用JSON提交，即application/json</span>

<span id="tips2">注2：param仅支持键值都是字符串的对象，如果值不是字符串则会根据各个端上的方式强行转换成字符串，例如Web会使用String()进行强制转换</span>

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 请求成功 | Promise.resolve() |
| 失败 | 请求失败 | Promise.reject()，详情见[这里](./HyExtError) |

其中请求成功的内容为：

| 参数 | 类型 | 备注 |
| - | - | - |
| rsp | Object | 响应内容 |

响应内容的结构为：

| 字段 | 类型 | 备注 |
| - | - | - |
| res | Number | 状态码，0为成功，非0为异常 |
| msg | String | 调用信息 |
| ebsResponse | Object | 具体响应内容 |

具体响应内容的结构为：

| 字段 | 类型 | 备注 |
| - | - | - |
| entity | String | 小程序后台响应的内容 |
| statusCode| Number | 小程序后台响应的HTTP状态码 |
| header | Object | 小程序后台响应的HTTP头 |
