### hyExt.context.showToast

> - 在直播间中显示Toast
> - 调用频次为1次/分钟
> - 内容需要经过秩序审核
> - since 1.1.0

#### 例子

```javascript
hyExt.context.showToast('foo').then(() => {
  hyExt.logger.info('显示成功')
}).catch(err => {
  hyExt.logger.warn('显示失败', err)
})
```

效果如下：

![web](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/sdk/toast-web.png)

![app](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/sdk/toast-app.jpg)

#### 参数

无

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 显示成功 | Promise.resolve() |
| 失败 | 显示失败 | Promise.reject(), 详情参考[这里](./HyExtError) |
