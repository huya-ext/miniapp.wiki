### hyExt.context.getUserInfo

> - 获取当前用户信息
> - 需要用户授权使用
> - since 1.1.0

#### 例子

```javascript
hyExt.context.getUserInfo().then(userInfo => {
  hyExt.logger.info('获取用户信息成功', userInfo)
}).catch(err => {
  hyExt.logger.warn('获取用户信息失败', err)
})
```

#### 参数

无

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 获取用户信息成功 | Promise.resolve() |
| 失败 | 获取用户信息失败 | Promise.reject()，详情见[这里](./HyExtError) |

其中获取成功的内容为：

| 参数 | 类型 | 备注 |
| - | - | - |
| userInfo | Object | 当前用户信息 |

用户信息的结构为：

| 字段 | 类型 | 备注 |
| - | - | - |
| userNick | String | 用户昵称 |
| userAvatarUrl | String | 用户头像地址 |
| userLevel | Number | 用户等级（since 1.3.0） |
