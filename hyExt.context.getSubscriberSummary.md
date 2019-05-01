### hyExt.context.getSubscriberSummary

> - 主播端专用
> - 获取当前主播的订阅概况（TODO）

#### 例子

```javascript
hyExt.context.getSubscriberSummary().then(subscriberSummary => {
  hyExt.info(subscriberSummary)   // 订阅了当前直播间的订阅者的信息
})
```

#### 参数

无

#### 返回

| 状态 | 说明 | 备注 | 备注2 |
| - | - | - | - |
| 成功 | 发起订阅成功 | `Promise.resolve()` | 结构TODO |