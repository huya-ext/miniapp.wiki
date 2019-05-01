### hyExt.observer.on

> - 监听扩展级的自定义消息
> - 主播端和观众端通用
> - 消息内容会使用`JSON.parse()`对原始消息内容进行反序列化

#### 例子

```javascript
hyExt.observer.on('foo', message => {
  hyExt.logger.info('收到扩展后台推送过来的消息', message)
})
```

#### 参数

| 参数名称 | 类型 | 备注 |
| - | - | - |
| topic | String | 消息名，由扩展自行定义 |
| callback | Function | 回调函数，其中`message`参数，表示消息内容 |

#### 返回

无