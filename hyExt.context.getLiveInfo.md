### hyExt.context.getLiveInfo

> - 获取当前直播间信息
> - since 1.2.0

#### 例子

```javascript
hyExt.context.getLiveInfo().then(liveInfo => {
  hyExt.logger.info('liveInfo', liveInfo)
}).catch(err => {
  hyExt.logger.warn('get liveInfo failed', err)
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
| liveInfo | Object | 直播间信息 |

直播间信息的结构为：

| 字段 | 类型 | 备注 |
| - | - | - |
| gameName | String | 品类，如果`isOn`为`false`，则为上次开播的品类 |
| liveCount | Number | 人气 ，如果`isOn`为`false`，则为上次开播的人气 |
| roomTitle | String | 直播间介绍如果`isOn`为`false`，则为上次开播的直播间介绍 |
| startTime | Number | 开播时间戳（毫秒)，如果`isOn`为`false`，则为上次开播的时间戳 |
| isOn | Boolean | 是否在播 |
