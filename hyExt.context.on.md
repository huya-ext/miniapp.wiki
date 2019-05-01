### hyExt.context.on

> - 监听平台级消息
> - 主播端和观众端通用
> - 消息内容是对象

#### 平台级消息名

| 消息名 | 说明 | 消息结构 | 字段说明 |
| - | - | - | - |
| subscribeSubmit | 当前观众订阅状态发生变化 | isSubscribed | 是否订阅当前主播 |
| giftSubmit | 当前观众送礼 | sendNick | 送礼人的昵称 |
| | | senderAvatarUrl | 送礼人的头像地址
| | | itemName | 礼物名称 |
| | | sendItemCount | 礼物数量 |
| | | sendItemComboHits | 送礼连击数 |
| barrageSubmit | 当前观众发送弹幕 | sendNick | 发言人的昵称 |
| | | senderAvatarUrl | 发言人的头像地址 |
| | | senderGender | 发言人的性别，女为`0`男为`1` |
| | | nobleLevel | 发言人的贵族等级 |
| | | fansLevel | 发言人的粉丝等级 |
| | | content | 发言内容 |

#### 例子

```javascript
hyExt.context.on('subscribeSubmit', isSubscribed => {
  hyExt.logger.info('收到平台订阅变化消息', isSubscribed)
})
```

#### 参数

| 参数名称 | 类型 | 备注 |
| - | - | - |
| topic | String | 消息名，由扩展自行定义 |
| callback | Function | 回调函数，其中`message`参数，表示消息内容，包括订阅状态、礼物、弹幕信息 |

#### 返回

无