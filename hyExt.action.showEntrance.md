### hyExt.action.showEntrance

> - 主播端专用
> - 显示当前小程序观众端的入口
> - 当小程序入口的显示受产品约束控制时，才需要用此API控制
> - since 1.4.0

#### 例子

```javascript
hyExt.action.showEntrance({
  extTypes: ''
}).then(() => {
  hyExt.logger.info('显示入口成功')
}).catch(err => {
  hyExt.logger.warn('显示入口失败', err)
})
```

#### 参数

传入一个对象作为参数，该对象的字段为

| 字段 | 类型 | 备注 |
| - | - | - |
| extTypes | String | 要显示入口的小程序类型枚举值，以逗号分隔 |

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 显示入口成功 | Promise.resolve() |
| 失败 | 显示入口失败 | Promise.reject()，详情见[这里](./HyExtError) |

#### 观众端小程序类型枚举

| 小程序类型 | 说明 |
| - | - |
| web_video_com | web互动通道面板 |
| app_panel | app互动通道面板 |