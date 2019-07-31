### hyExt.context.getSubscribeInfo

> - 观众端专用
> - 获取当前观众是否订阅当前主播
> - 观众没登陆的时候返回`false`
> - since 1.1.0

#### 例子

```javascript
hyExt.context.getSubscribeInfo().then(isSubscribed => {
  hyExt.logger.info(isSubscribed)
})
```

#### 参数

无

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 获取订阅状态成功 | Promise.resolve() |
| 失败 | 获取订阅状态失败 | Promise.reject()，详情见[这里](./HyExtError) |

其中获取成功的内容为：

| 参数 | 类型 | 备注 |
| - | - | - |
| isSubcribed | Boolean | 当前观众是否订阅主播 |
