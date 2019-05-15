### hyExt.requestEbs

> - 使用代理调用扩展后台接口
> - 需要用户授权使用
> - 后台接口需要支持[CORS](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Access_control_CORS)

#### 例子

```javascript
hyExt.requestEbs({
  header: { 'x-header', 'foo' },
  host: 'ebs.com',
  port: 80,
  path: '/path/to/service',
  httpMethod: 'POST',
  param: { 'a': 'b', 'c': 'd' },
  cookies: { 'e': 'f', 'g': 'h' }
}).then(({ res, msg, ebsResponse: { entity, status, header } }) => {
  hyExt.logger.info('调用成功', entity, status, header)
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
| host | String | 扩展后台主机名 |
| port | Number | 扩展后台端口号 |
| path | String | 扩展后台服务路径 |
| httpMethod | String | HTTP方法 |
| param | Object | 参数 |
| cookies | Object | 模拟cookie |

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
| entity | String | 扩展后台响应的内容 |
| status | Number | 扩展后台响应的HTTP状态码 |
| header | Object | 扩展后台响应的HTTP头 |