### hyExt.stream.addZone

> - 截取小程序的某个元素并让其内容显示到视频流中，截取的内容可以在开播端的“预览”界面进行编辑
> - 调用本接口后，页面滚动，截取的范围不会随着滚动而滚动，所以要取的最好的效果需要传入一个不跟随页面滚动的元素
> - Web传入的参数类型为HTMLElement
> - PC H5小程序专用
> - since 1.2.0

#### 例子

```javascript
hyExt.stream.addZone(document.getElementById('zone')).then(() => {
  hyExt.logger.info('截取投射区域成功')
}).catch(err => {
  hyExt.logger.warn('截取投射区域失败', err)
})
```

#### 参数

| 参数 | 类型 | 备注 |
| - | - | - |
| elem | HTMLElemnt | 截取的HTML元素 |

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 截取成功 | Promise.resolve() |
| 失败 | 截取失败 | Promise.reject()，详情参考[这里](./HyExtError) |
