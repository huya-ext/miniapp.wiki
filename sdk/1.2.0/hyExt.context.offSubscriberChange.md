### hyExt.context.offSubscriberChange

> - 主播端专用
> - 取消有新订阅观众的消息的监听
> - since 1.1.0

#### 例子

```javascript
hyExt.context.offSubscriberChange()
```

#### 参数

无

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 取消成功 | `Promise.resolve()` |
| 失败 | 取消失败 | `Promise.reject()`，详情见[这里](./HyExtError) |
