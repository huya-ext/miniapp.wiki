### hyExt.onLoad

> - 监听SDK load的生命周期
> - 小程序已加载，小程序业务代码可以做一些跟授权无关的初始化动作
> - since 1.1.0

#### 例子

```javascript
hyExt.onLoad(() => {
  hyExt.logger.info('loaded')
})
```

#### 参数

| 参数名称 | 类型 | 备注 |
| - | - | - |
| callback | Function | 回调函数 |

#### 返回

无
