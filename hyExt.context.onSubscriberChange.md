### hyExt.context.onSubscriberChange

> - 主播端专用
> - 监听当前主播有新订阅观众的消息
> - 需要给出对应的过滤条件
> - 只保留最新的一次监听
> - since 1.1.0

#### 例子

```javascript
hyExt.context.onSubscriberChange({
  userNick: 'foo'
}, subscriberInfo => {
  hyExt.logger.info('有新订阅观众', subscriberInfo)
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
| userNick | String | 用户昵称关键字 |

其中新观众订阅信息的结构：

```javascript
// subscriberInfo
{
  subscriberList: [{
    userNick: 'foo'  // 用户昵称
  }, {
    userNick: 'bar'
  }]
}
```

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 监听消息成功 | `Promise.resolve()` |
| 失败 | 监听消息失败 | `Promise.reject()`，详情见[这里](./HyExtError) |
