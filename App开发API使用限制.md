# App开发API使用限制

App开发小程序不允许使用受限接口，如果使用了会导致审核被拒！受限接口如下：

## 不允许使用以下js接口

- XMLHttpRequest
- WebSocket
- fetch
- EventSource
- Function
- eval
- alert
- Worker
- SharedWorker
- ServiceWorker
- File
- FileList
- FileReader

## Image组件的图片来源仅支持本地图片和指定域名图片
hyext rn项目中的Image组件不允许使用以下来源的图片:

- base64格式

```js
<Image
          source={{uri: 'data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADMAAAAzCAYAAAA6oTAqAAAAEXRFWHRTb2Z0d2FyZQBwbmdjcnVzaEB1SfMAAABQSURBVGje7dSxCQBACARB+2/ab8BEeQNhFi6WSYzYLYudDQYGBgYGBgYGBgYGBgYGBgZmcvDqYGBgmhivGQYGBgYGBgYGBgYGBgYGBgbmQw+P/eMrC5UTVAAAAABJRU5ErkJggg=='}}
        /> //不支持

```
当App.js代码中出现上述类型图片时，模拟调试器界面如下图所示。
![](media/15572306885666/15573882267589.jpg)

hyext rn项目中只允许使用以下图片：

- 指定域名的url图片，目前支持以下域名：
1. hyext.com
2. msstatic.com
3. huya.com

- require格式的本地图片

```js
<Image
          source={require('./react-native/img/favicon.png')}
        /> //支持
```
hyext框架将对require进行处理，上传rn项目时自动上传到虎牙服务器，并转换成url。

## 不允许使用React Native WebView组件
hyext rn项目中不允许使用WebView组件。当App.js代码中使用了WebView组件，模拟调试器界面如下图所示。

![](media/15572306885666/15573883990489.jpg)

## 不允许使用React Native Linking组件

## 不允许使用React Native Alert、AlertIOS、ToastAndroid组件