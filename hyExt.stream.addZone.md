### hyExt.stream.addZone

> - 截取小程序的某个元素并让其内容显示到视频流中，截取的内容可以在开播端的“预览”界面进行编辑
> - 调用本接口后，页面滚动，截取的范围不会随着滚动而滚动，所以要取的最好的效果需要传入一个不跟随页面滚动的元素
> - Web传入的参数类型为HTMLElement
> - PC主播端小程序专用
> - 支持设置某个颜色作为透明色叠加到视频流中
> - since 1.2.0

#### 例子

```javascript
hyExt.stream.addZone(document.getElementById('zone')).then(() => {
  hyExt.logger.info('创建白板成功')
}).catch(err => {
  hyExt.logger.warn('创建白板失败', err)
})
```

#### 参数

| 参数 | 类型 | 备注 |
| - | - | - |
| elem | HTMLElemnt | 截取的HTML元素 |
| options | Object | 选项 |

其中选项的结构为：

| 字段 | 类型 | 备注 |
| - | - | - |
| screenColor | String | 指定删除颜色，格式为‘#rrggbb'，默认为空。例如，白色背景指定'#ffffff'后，背景为透明底 |

#### 返回

| 状态 | 说明 | 备注 |
| - | - | - |
| 成功 | 创建成功 | Promise.resolve() |
| 失败 | 创建失败 | Promise.reject()，详情参考[这里](./HyExtError) |
