### hyExt.context.leadGift

> - 观众端专用
> - 发起引导送礼的交互
> - 一般需要和监听当前用户送礼的消息配合使用
> - since 1.1.0

#### 例子

```javascript
// 使用端上的事件监听获取送礼结果
hyExt.context.on('giftSubmit', giftInfo => {...})
// 弹出端上的送礼引导UI
hyExt.context.leadGift().then(() => {
  hyExt.logger.info('发起送礼成功')
}).catch(err => {
  hyExt.logger.warn('发起送礼失败', err)
})
```

#### 参数

无

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 发起送礼成功 | Promise.resolve() |
| 失败 | 发起送礼失败 | Promise.reject(), 详情参考[这里](./HyExtError) |
