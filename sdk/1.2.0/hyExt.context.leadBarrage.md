### hyExt.context.leadBarrage

> - 观众端专用
> - 发起引导发言的交互
> - 一般需要和监听当前用户发言的消息配合使用
> - since 1.1.0

#### 例子

```javascript
// 使用端上的事件监听获取发言结果
hyExt.context.on('barrageSubmit', barrageInfo => {...})
// 弹出端上的发言引导UI
hyExt.context.leadBarrage().then(() => {
  hyExt.logger.info('发起发言成功')
}).catch(err => {
  hyExt.logger.warn('发起发言失败', err)
})
```

#### 参数

无

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 发起发言成功 | Promise.resolve() |
| 失败 | 发起发言失败 | Promise.reject(), 详情参考[这里](./HyExtError) |
