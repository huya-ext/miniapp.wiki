### hyExt.context.leadSubscribe

> - 观众端专用
> - 发起订阅的交互
> - 用户完成交互后自动帮用户订阅当前直播间
> - 报错：当用户已经订阅了当前直播间
> - 报错：当用户处于上次的交互中
> - since 1.1.0

#### 例子

```javascript
// 使用端上的事件监听获取订阅结果
hyExt.context.on('subscribeSubmit', isSubscribed => {...})
// 弹出端上的订阅引导UI
hyExt.context.leadSubscribe().then(() => {
  hyExt.logger.info('发起订阅成功')
}).catch(err => {
  hyExt.logger.warn('发起订阅失败', err)
})
```

#### 参数

无

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 发起订阅成功 | Promise.resolve() |
| 失败 | 发起订阅失败 | Promise.reject(), 详情参考[这里](./HyExtError) |
