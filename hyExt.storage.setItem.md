### hyExt.storage.setItem

> - 主播端专用
> - 设置存储的数据
> - since 1.1.0

#### 例子

```javascript
hyExt.storage.setItem('key', 'value').then(() => {
  hyExt.logger.info('设置成功', value)
}).catch(err => {
  hyExt.logger.warn('设置失败', err)
})
```

#### 参数

| 参数 | 类型 | 备注 |
| - | - | - |
| key | String | 键 |
| value | String | 值 |

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 设置成功 | Promise.resolve() |
| 失败 | 设置失败 | Promise.reject()，详情见[这里](./HyExtError) |
