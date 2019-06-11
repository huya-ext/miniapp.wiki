### hyExt.stream.removeZone

> - 删除投射区域
> - since 1.2.0

#### 例子

以Web端举例：

```javascript
hyExt.stream.removeZone().then(() => {
  hyExt.logger.info('删除投射区域成功')
}).catch(err => {
  hyExt.logger.warn('删除投射区域失败', err)
})
```

#### 参数

无

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 删除成功 | Promise.resolve() |
| 失败 | 删除失败 | Promise.reject()，详情参考[这里](./HyExtError) |
