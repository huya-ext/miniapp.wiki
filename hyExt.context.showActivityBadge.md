### hyExt.context.showActivityBadge

> - 观众端专用
> - 显示互动通道红点
> - since 1.1.0

#### 例子

```javascript
hyExt.context.showActivityBadge().then(() => {
  hyExt.logger.info('显示成功')
}).catch(err => {
  hyExt.logger.warn('显示失败', err)
})
```

效果如下：

![web](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/sdk/activity-badge-web.png)

![app](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/sdk/activity-badge-app.jpg)

#### 参数

无

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 发起送礼成功 | Promise.resolve() |
| 失败 | 发起送礼失败 | Promise.reject(), 详情参考[这里](./HyExtError) |
