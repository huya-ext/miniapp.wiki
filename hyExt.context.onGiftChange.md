### hyExt.context.onGiftChange

> - 监听当前主播有收到新礼物的消息
> - 需要给出对应的过滤条件
> - 只保留最新的一次监听
> - 最大触发频率为每50毫秒一条
> - since 1.1.0

#### 例子

```javascript
hyExt.context.onGiftChange({
  sendNick: 'foo'
}, giftInfo => {
  hyExt.logger.info('有新礼物', giftInfo)
}).then(() => {
  hyExt.logger.info('监听成功')
}).catch(err => {
  hyExt.logger.warn('监听失败', err)
})
```

#### 参数

| 参数 | 类型 | 备注 |
| - | - | - |
| options | Object | 过滤条件 |
| callback | Function | 消息处理函数 |

其中过滤条件的结构是：

| 字段 | 类型 | 备注 |
| - | - | - |
| sendNick | String | 用户昵称关键字 |
| itemName| String | 礼物名称关键字 |
| minSendItemCount | Number | 礼物数量的最小值 |
| minSendItemComboHits | Number | 礼物连击的最小值 |

其中礼物信息的结构：

| 字段 | 类型 | 备注 |
| - | - | - |
| sendNick | String | 送礼人昵称 |
| senderAvatarUrl | String | 送礼人的头像地址 |
| itemName | String | 礼物名称 |
| sendItemCount | Number | 礼物数量 |
| sendItemComboHits | Number | 送礼连击数 |

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 监听消息成功 | `Promise.resolve()` |
| 失败 | 监听消息失败 | `Promise.reject()`，详情见[这里](./HyExtError) |
