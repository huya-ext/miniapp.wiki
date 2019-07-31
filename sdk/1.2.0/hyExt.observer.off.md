### hyExt.observer.off

> - 取消监听小程序级的自定义消息
> - 主播端和观众端通用
> - since 1.1.0

#### 例子

```javascript
// 只需监听一次的场景
let handler = message => {
  hyExt.logger.info('收到小程序后台推送过来的消息', message)
  hyExt.observer.off('foo', handler)
}
hyExt.observer.on('foo', handler)
```

#### 参数

| 参数名称 | 类型 | 备注 |
| - | - | - |
| topic | String | 要取消监听的消息名 |
| callback | Function | 之前监听的回调函数 |

#### 返回

无
