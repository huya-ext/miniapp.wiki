### hyExt.context.getStreamerInfo

> - 获取当前主播信息
> - since 1.3.0

#### 例子

```javascript
hyExt.context.getStreamerInfo().then(streamerInfo => {
  hyExt.logger.info('获取主播信息成功', streamerInfo)
}).catch(err => {
  hyExt.logger.warn('获取主播信息失败', err)
})
```

#### 参数

无

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 获取主播信息成功 | Promise.resolve() |
| 失败 | 获取主播信息失败 | Promise.reject()，详情见[这里](./HyExtError) |

其中获取成功的内容为：

| 参数 | 类型 | 备注 |
| - | - | - |
| streamerInfo | Object | 当前主播信息 |

主播信息的结构为：

| 字段 | 类型 | 备注 |
| - | - | - |
| streamerNick | String | 主播昵称 |
| streamerAvatarUrl | String | 主播头像地址 |
| streamerSex | Number | 1表示男，2表示女 |
| streamerRoomId | String | 房间号 |
| streamerLevel | Number | 主播等级 |
