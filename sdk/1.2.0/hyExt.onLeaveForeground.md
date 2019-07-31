### hyExt.onLeaveForeground

> - 监听小程序离开前台生命周期
> - since 1.1.0

#### 例子

```javascript
hyExt.onLeaveForeground(() => {
  hyExt.logger.info('leave foreground')
})
```

#### 参数

| 参数名称 | 类型 | 备注 |
| - | - | - |
| callback | Function | 回调函数 |

#### 返回

无
