### hyExt.context.getGiftConf

> - 获取当前直播间礼物配置
> - since 1.3.0

#### 例子

```javascript
hyExt.context.getGiftConf().then(giftConf => {
  giftConf.forEach((item, index) => {
    let { giftId, giftName, giftLogo, giftPriceHuya } = item
    hyExt.logger.info(giftId, giftName, giftLogo, giftPriceHuya)
  })
}).catch(err => {
  hyExt.logger.warn('get gift config failed', err)
})
```

#### 参数

无

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 获取成功 | Promise.resolve() |
| 失败 | 获取失败 | Promise.reject()，详情参考[这里](./HyExtError) |

其中获取成功的内容为

| 参数 | 类型 | 备注 |
| - | - | - |
| giftConf | Array | 当前直播间的礼物配置 |

礼物配置每个项目的结构为：

| 字段 | 类型 | 备注 |
| - | - | - |
| giftId | String | 外部礼物Id |
| giftName | String | 礼物名称 |
| giftLogo | String | 礼物图标 |
| giftGif | String | 小程序图标（gif动图） |
| giftPriceHuya | Number | 礼物价格（虎牙币） |
| giftPriceGreenBean | Number | 礼物价格（金豆）|
| giftPriceWhiteBean | Number | 礼物价格（银豆），-1表示此礼物不支持使用银豆购买 |
