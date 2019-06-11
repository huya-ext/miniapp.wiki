### hyExt.requestEbs

> - 使用代理调用小程序后台接口
> - 需要用户授权使用
> - 后台接口需要支持[CORS](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Access_control_CORS)
> - 代理请求会加上`authorization <token>`头，小程序后台服务可以根据这个头校验当前请求是否从虎牙小程序平台发出
> - since 1.1.0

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
| httpMethod | String | HTTP方法 |
| param | Object | 参数 |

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
