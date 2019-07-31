### hyExt.storage.getItem

> - 根据键获取存储的数据
> - since 1.1.0

#### 例子

```javascript
hyExt.storage.getItem('key').then(value => {
  hyExt.logger.info('获取成功', value)
}).catch(err => {
  hyExt.logger.warn('获取失败', err)
})
```

#### 参数

| 参数 | 类型 | 备注 |
| - | - | - |
| key | String | 键 |

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 获取成功 | Promise.resolve() |
| 失败 | 获取失败 | Promise.reject()，详情见[这里](./HyExtError) |

其中获取成功的内容为：

| 参数 | 类型 | 备注 |
| - | - | - |
| value | String | 对应的值 |
