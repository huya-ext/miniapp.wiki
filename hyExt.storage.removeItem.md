### hyExt.storage.removeItem

> - 主播端专用
> - 删除存储中指定的键
> - since 1.1.0

#### 例子

```javascript
hyExt.storage.removeItem('key').then(() => {
  hyExt.logger.info('删除成功', value)
}).catch(err => {
  hyExt.logger.warn('删除失败', err)
})
```

#### 参数

| 参数 | 类型 | 备注 |
| - | - | - |
| key | String | 键 |

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 删除成功 | Promise.resolve() |
| 失败 | 删除失败 | Promise.reject()，详情见[这里](./HyExtError) |
