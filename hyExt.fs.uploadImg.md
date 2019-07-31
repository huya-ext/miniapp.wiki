### hyExt.fs.uploadImg

> - 上传一个图片，上传成功后返回图片地址
> - 调用该接口时弹出系统选择图片的UI，选择图片后自动上传
> - 大小限制：1M

#### 例子

```javascript
hyExt.fs.uploadImg().then(({ url }) => {
  hyExt.logger.info('上传图片成功', url)
}).catch(err => {
  hyExt.logger.warn('上传图片失败失败', err)
})
```

#### 参数

无

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 上传成功 | Promise.resolve() |
| 失败 | 上传失败 | Promise.reject()，详情参考[这里](./HyExtError) |

其中上传成功的返回一个对象，其中：

| 字段 | 类型 | 备注 |
| - | - | - |
| url | String | 图片地址 |
