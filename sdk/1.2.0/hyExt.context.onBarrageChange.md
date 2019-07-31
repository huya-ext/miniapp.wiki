### hyExt.context.onBarrageChange

> - 监听当前主播有收到新弹幕的消息
> - 需要给出对应的过滤条件
> - 只保留最新的一次监听
> - 最大触发频率为每50毫秒一条
> - since 1.1.0

#### 例子

```javascript
hyExt.context.onBarrageChange({
  sendNick: 'foo'
}, barrageInfo => {
  hyExt.logger.info('有新弹幕', barrageInfo)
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
| content | String | 发言内容关键字 |
| nobleLevel | Number | 贵族等级 |
| fansLevel | Number | 粉丝等级 |

其中弹幕信息的结构：

| 字段 | 类型 | 备注 |
| - | - | - |
| sendNick | String | 送礼人昵称 |
| senderAvatarUrl | String | 送礼人的头像地址 |
| senderGender | Number | 发言人的性别，`0`为女，`1`为男 |
| nobleLevel | Number | 贵族等级 |
| fansLevel | Number | 粉丝等级 |
| content | String | 发言内容 |

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 监听消息成功 | `Promise.resolve()` |
| 失败 | 监听消息失败 | `Promise.reject()`，详情见[这里](./HyExtError) |
