### hyExt.observer.emit

> - 触发扩展级消息
> - 主播端专用
> - 消息内容是字符串
> - 频率限制（每分钟最高请求10次）

#### 例子

```javascript
let handler = message => {
  hyExt.logger.info('收到扩展后台推送过来的消息', message)
}
hyExt.observer.on('foo', handler)
// 触发消息
hyExt.observer.emit('foo', 'test')
```

#### 参数

| 参数名称 | 类型 | 备注 |
| - | - | - |
| topic | String | 触发的消息名 |
| callback | Function | 消息内容 |

#### 返回

| 状态 | 说明 |
| - | - |
| Promise.resolve() | 发送成功 |
| Promise.reject() | 发送失败，详情参考[这里](./HyExtError) |