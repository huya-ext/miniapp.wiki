### hyExt.observer.on

> - 监听小程序级的自定义消息
> - 主播端和观众端通用
> - 消息内容是字符串
> - since 1.1.0

#### 例子

```javascript
hyExt.observer.on('foo', message => {
  hyExt.logger.info('收到小程序后台推送过来的消息', message)
})
```

#### 参数

| 参数名称 | 类型 | 备注 |
| - | - | - |
| topic | String | 消息名，由小程序自行定义 |
| callback | Function | 回调函数 |

其中回调函数的参数为：

| 参数名称 | 类型 | 备注 |
| - | - | - |
| message | String | 消息内容 |

#### 返回

无
