### hyExt.request

> - 使用代理调用小程序后台接口
> - 需要用户授权使用
> - 在开发工具直接调用的情况下后台接口需要支持[CORS](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Access_control_CORS)
> - 代理服务会在请求头部(http header)加上`authorization <token>`头，小程序后台服务可以根据这个头校验当前请求是否从虎牙小程序平台发出，并且可解密获取更多[信息](https://github.com/huya-ext/miniapp/wiki/hyExt.requestEbs#authorization-%E8%A7%A3%E5%AF%86)
> - 回包大小限制：64KB
> - since 1.3.0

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
hyExt.request({
  header: {
    'x-header': 'foo',
    'x-header-2': 'bar'
  },
  url: 'https://ebs.com:8999/path?foo=bar',
  method: 'POST',
  dataType: 'json',
  data: {
    foo: 'bar'
  }
}).then(({ data, statusCode, header }) => {
  hyExt.logger.info('调用成功', data, statusCode, header)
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
| header | Object | 自定义的HTTP头，可选 |
| url | String | 请求地址，包括协议、主机名、端口、路径和查询字符串 |
| method | String | HTTP方法(支持GET，POST[[注1]](#tips1)，PUT，DELETE)，默认为GET |
| data | Object | 当请求方法不是GET的时候会作为请求的Body发送，使用JSON.stringify()序列化 |
| dataType | String | 返回的数据格式，默认为json，返回的数据使用JSON.parse()反序列化，设置为text则不进行反序列化 |

<span id="tips1">注1：POST形式目前仅允许使用JSON提交，即application/json</span>

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 请求成功 | Promise.resolve() |
| 失败 | 请求失败 | Promise.reject()，详情见[这里](./HyExtError) |

其中请求成功的内容为：

| 参数 | 类型 | 备注 |
| - | - | - |
| res | Object | 响应内容 |

响应内容的结构为：

| 字段 | 类型 | 备注 |
| - | - | - |
| data | String/Object | 开发者服务器返回的数据 |
| statusCode | Number | 开发者服务器返回的HTTP状态码 |
| header | Object | 开发者服务器返回的Response Header |
