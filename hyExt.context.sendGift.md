### hyExt.context.sendGift

> - 指定某个礼物给当前主播送礼
> - 需要用户授权使用
> - since 1.3.0

#### 例子

```javascript
hyExt.context.sendGift({
  giftId: 'xxx',
  giftCount: 10
}).then(() => {
  hyExt.logger.info('送礼成功')
}).catch(err => {
  hyExt.logger.warn('送礼失败', err)
})
```

#### 参数

| 参数 | 类型 | 备注 |
| - | - | - |
| options | Object | 请求参数 |

请求参数的结构为：

| 字段 | 类型 | 备注 |
| - | - | - |
| giftId | String | 礼物Id，通过hyExt.context.getGiftConf()方法获取 |
| giftCount | Number | 礼物个数 |

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 送礼成功 | Promise.resolve() |
| 失败 | 送礼失败 | Promise.reject()，详情参考[这里](./HyExtError) |
