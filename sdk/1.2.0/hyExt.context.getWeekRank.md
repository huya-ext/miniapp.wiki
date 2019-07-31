### hyExt.context.getWeekRank

> - 获取当前直播间周贡榜信息
> - since 1.2.0

#### 例子

```javascript
hyExt.context.getWeekRank().then(weekRank => {
  weekRank.forEach((index, item) => {
    let { userNick, userAvatarUrl, score } = item
    hyExt.logger.info((index + 1) + ': ' + userNick + ' ' + score)
  })
}).catch(err => {
  hyExt.logger.warn('get weekRank failed', err)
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
| weekRank | Array | 周贡榜数据 |

周贡榜每个项目的结构为：

| 字段 | 类型 | 备注 |
| - | - | - |
| userNick | String | 用户昵称 |
| userAvatarUrl | String | 用户头像地址 |
| score | Number | 贡献值 |
