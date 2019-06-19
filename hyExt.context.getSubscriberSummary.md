### hyExt.context.getSubscriberSummary

> - 主播端专用
> - 获取当前主播的订阅概况
> - since 1.1.0

#### 例子

```javascript
hyExt.context.getSubscriberSummary().then(subscriberSummary => {
  hyExt.logger.info(subscriberSummary)   // 订阅了当前直播间的订阅者的信息
})
```

#### 参数

无

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 获取订阅概况成功 | Promise.resolve() |
| 失败 | 获取订阅概况失败 | Promise.reject()，详情见[这里](./HyExtError) |

其中获取成功的内容为：

| 参数 | 类型 | 备注 |
| - | - | - |
| subscribeSummary | Object | 订阅概况 |

其中订阅概况的结构为：

```javascript
{
  subscribeCount: 5 // 当前主播订阅人数
}
```
