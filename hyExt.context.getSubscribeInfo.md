### hyExt.context.getSubscribeInfo

> - 观众端专用
> - 获取当前观众是否订阅当前主播
> - 观众没登陆的时候返回`false`

#### 例子

```javascript
hyExt.context.getSubscribeInfo().then(isSubscribed => {
  hyExt.info(isSubscribed)
})
```

#### 参数

无

#### 返回

| 状态 | 说明 | 备注 | 备注2 |
| - | - | - | - |
| 成功 | 发起订阅成功 | 返回`Promise.resolve()` | 已订阅为`true`未订阅为`false` |