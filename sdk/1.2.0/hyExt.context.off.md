### hyExt.context.off

> - 取消监听当前用户(观众/主播)发生的事件
> - 主播端和观众端通用
> - since 1.1.0

#### 例子

```javascript
// 只需监听一次的场景
let handler = isSubscribed => {
  hyExt.logger.info('收到事件消息', isSubscribed)
  hyExt.context.off('subscribeSubmit', handler)
}
hyExt.context.on('subscribeSubmit', handler)
```

#### 参数

| 参数名称 | 类型 | 备注 |
| - | - | - |
| topic | String | 要取消监听的消息名 |
| callback | Function | 之前监听的回调函数 |

#### 返回

无
