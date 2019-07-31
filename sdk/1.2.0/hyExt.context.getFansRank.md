### hyExt.context.getFansRank

> - 获取当前直播间粉丝榜信息
> - since 1.2.0

#### 例子

```javascript
hyExt.context.getFansRank().then(fansRank => {
  let { badgeName, rank } = fansRank
  rank.forEach((index, item) => {
    let { userNick, userAvatarUrl, score, fansLevel } = item
    hyExt.logger.info((index + 1) + ': ' + userNick + ' ' + score)
  })
}).catch(err => {
  hyExt.logger.warn('get fansRank failed', err)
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
| fansRank | Object | 粉丝榜数据 |

结构为：

| 字段 | 类型 | 备注 |
| - | - | - |
| badgeName | String | 粉丝标签名 |
| rank | Array | 榜单数据 |

榜单数据每个项目的结构为：

| 字段 | 类型 | 备注 |
| - | - | - |
| userNick | String | 用户昵称 |
| userAvatarUrl | String | 用户头像地址 |
| score | Number | 贡献值 |
| fansLevel | Number | 粉丝等级 |
