### hyExt.onUnload【暂不提供】

> - 监听SDK unload的生命周期
> - 小程序由于某些原因被强制关闭，小程序业务代码可以在这个回调中做一些资源回收的动作
> - 【暂不提供】

#### 例子

```javascript
hyExt.onUnload(() => {
  hyExt.logger.info('unload')
})
```

#### 参数

| 参数名称 | 类型 | 备注 |
| - | - | - |
| callback | Function | 回调函数 |

#### 返回

无
