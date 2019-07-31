### hyExt.context.on

> - 监听当前用户(观众/主播)发生的事件
> - 主播端和观众端通用
> - 消息内容是对象
> - since 1.1.0

#### 例子

```javascript
hyExt.context.on('subscribeSubmit', isSubscribed => {
  hyExt.logger.info('收到当前观众的订阅事件', isSubscribed)
})
```

#### 参数

| 参数 | 类型 | 备注 |
| - | - | - |
| topic | String | 消息名，由小程序自行定义 |
| callback | Function | 回调函数 |

#### 平台级消息名

| 消息名 | 备注 |
| - | - |
| subscribeSubmit | 【观众端】当前观众订阅状态发生变化 |
| giftSubmit | 【观众端】当前观众送礼 |
| barrageSubmit | 当前用户发送弹幕 |

其中subscribeSubmit的消息内容是：

| 参数 | 类型 | 备注 |
| - | - | - |
| isSubscribed | Boolean | 当前观众是否订阅了主播 |

其中giftSubmit的消息内容是：

| 参数 | 类型 | 备注 |
| - | - | - |
| giftInfo | Object | 礼物的信息 |

礼物信息的具体字段是：

| 字段 | 类型 | 备注 |
| - | - | - |
| sendNick | String | 送礼人的昵称 |
| senderAvatarUrl | String | 送礼人的头像地址 |
| itemName | String | 礼物名称 |
| sendItemCount | Number | 礼物数量 |
| sendItemComboHits | Number | 送礼连击数 |

其中barrageSubmit的消息内容是：

| 参数 | 类型 | 备注 |
| - | - | - |
| barrageInfo | Object | 发言的信息 |

发言信息的具体字段是：

| 字段 | 类型 | 备注 |
| - | - | - |
| sendNick | String | 发言人的昵称 |
| senderAvatarUrl | String | 发言人的头像地址 |
| senderGender | Number | 发言人的性别，女为`0`男为`1` |
| nobleLevel | Number | 发言人的贵族等级 |
| fansLevel | Number | 发言人的粉丝等级 |
| content | String | 发言内容 |

#### 返回

无
