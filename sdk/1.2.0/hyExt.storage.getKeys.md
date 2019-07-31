### hyExt.storage.getKeys

> - 主播端专用
> - 获取存储中的所有键的集合
> - since 1.1.0

#### 例子

```javascript
hyExt.storage.getKeys().then(keys => {
  hyExt.logger.info('获取成功', keys)
}).catch(err => {
  hyExt.logger.warn('获取失败', err)
})
```

#### 参数

无

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 获取成功 | Promise.resolve() |
| 失败 | 获取失败 | Promise.reject()，详情见[这里](./HyExtError) |

其中获取成功的内容为：

| 参数 | 类型 | 备注 |
| - | - | - |
| keys | Array | 键的集合 |
