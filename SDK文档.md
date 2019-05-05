# 前端扩展SDK接口

## 接口概述

| 模块 | 接口名 | 说明 |
| - | - | - |
| 扩展消息 | [hyExt.observer.on](./hyExt.observer.on) | 监听扩展消息 |
| | [hyExt.observer.off](./hyExt.observer.off) | 取消监听扩展消息 |
| | [hyExt.observer.emit](./hyExt.observer.emit) | 【主播】触发扩展消息 |
| 宿主（消息） | [hyExt.context.on](./hyExt.context.on) | 监听宿主消息 |
| | [hyExt.context.off](./hyExt.context.off) | 取消监听宿主消息 |
| 宿主（订阅） | [hyExt.context.leadSubscribe](./hyExt.context.leadSubscribe) | 【观众】发起订阅 |
| | [hyExt.context.getSubscribeInfo](./hyExt.context.getSubscribeInfo) | 【观众】获取当前观众是否已订阅 |
| | [hyExt.context.getSubscriberSummary](./hyExt.context.getSubscriberSummary) | 【主播】获取当前主播的订阅概况 |
| | [hyExt.context.onSubscriberChange](./hyExt.context.onSubscriberChange) | 【主播】监听订阅变化消息 |
| 宿主（礼物） | [hyExt.context.leadGift](./hyExt.context.leadGift) | 【观众】发起送礼引导 |
| | [hyExt.context.onGiftChange](./hyExt.context.onGiftChange) | 监听礼物变化消息 |
| 宿主（弹幕） | [hyExt.context.leadBarrage](./hyExt.context.leadBarrage) | 【观众】发起发言引导 |
| | [hyExt.context.onBarrageChange](./hyExt.context.onBarrageChange) | 监听弹幕变化消息 |
| 宿主（UI） | [hyExt.context.showActivityBadge](./hyExt.context.showActivityBadge) | 显示互动通道红点 |
| | [hyExt.context.showToast](./hyExt.context.showToast) | 显示Toast提示 |
| 宿主（用户） | [hyExt.context.getUserInfo](./hyExt.context.getUserInfo) | 获取用户信息 |
| 日志 | hyExt.logger.debug | 记录DEBUG级别日志 |
| | hyExt.logger.info | 记录INFO级别日志 |
| | hyExt.logger.warn | 记录WARN级别日志 |
| | hyExt.logger.error | 记录ERROR级别日志 |
| 存储 | [hyExt.storage.getItem](./hyExt.storage.getItem) | 获取值 |
| | [hyExt.storage.setItem](./hyExt.storage.setItem) | 【主播】设置值 |
| | [hyExt.storage.getKeys](./hyExt.storage.getKeys) | 【主播】获取键的集合 |
| | [hyExt.storage.removeItem](./hyExt.storage.removeItem) | 【主播】删除值 |
| 代理 | [hyExt.requestEbs](./hyExt.requestEbs) | 调用网络（扩展后台） |
| 生命周期 | [hyExt.onLoad](./hyExt.onLoad) | 监听load消息 |
| | [hyExt.onUnload](./hyExt.onUnload) | 监听unload消息 |
| | [hyExt.onEnterForeground](./hyExt.onEnterForeground) | 监听进入前台消息 |
| | hyExt.onLeaveForeground | 监听退出前台消息 |

### `hyExt.context.leadGift()`

**【观众端专用】**发起端上的送礼引导，需要与监听宿主的`giftSubmit`消息配合使用：

```javascript
// 弹出端上的送礼引导UI
hyExt.context.leadGift().then(() => {
  // 使用端上的事件监听获取送礼结果
  hyExt.context.on('giftSubmit', giftInfo => {...})
}).catch(err => {
  hyExt.logger.warn('引导失败')
})
```

返回一个`Promise`：

1. 当成功调起引导UI时`resolve`。
2. 调用该之后用户没完成交互的情况下，再次调用该API时`reject`。

其中`giftInfo`为礼物信息，结构为：

* `sendNick`：送礼人的昵称
* `senderAvatarUrl`：送礼人的头像地址
* `itemName`：礼物名称
* `sendItemCount`：礼物数量
* `sendItemComboHits`：送礼连击数

### `hyExt.context.onGiftChange(options, giftInfo => void)`

**【通用】**监听全局礼物消息，其中：

1. `options`：过滤条件，除了通用的过滤类型，还包括：
    * `itemName`：礼物名称关键字
    * `minSendItemCount`：礼物数量超过这个值才监听
    * `minSendItemComboHits`：连击数量超过这个值才监听
2. 回调函数，其中：
    1. `giftInfo`：礼物信息，见上文。

### `hyExt.context.leadBarrage()`

**【观众端专用】**发起端上的发送弹幕引导，需要与监听宿主的`barrageSubmit`消息配合使用：

```javascript
// 弹出端上的发送弹幕引导UI
hyExt.context.leadBarrage().then(() => {
  // 使用端上的事件监听获取发送弹幕结果
  hyExt.context.on('barrageSubmit', barrageInfo => {...})
}).catch(err => {
  hyExt.logger.warn('引导失败')
})

```

返回一个`Promise`：

1. 当成功调起引导UI时`resolve`。
2. 调用该之后用户没完成交互的情况下，再次调用该API时`reject`。

其中`barrageInfo`为弹幕信息，结构为：

* `sendNick`：发言人的昵称
* `senderAvatarUrl`：发言人的头像地址
* `senderGender`：发言人的性别
* `nobleLevel`：发言人的贵族等级
* `fansLevel`：发言人的粉丝等级
* `content`：弹幕内容

### `hyExt.context.onBarrageChange(options, barrageInfo => void)`

**【通用】**监听全局弹幕消息，其中：

1. `options`：过滤条件，除了通用的过滤类型，还包括：
    * `content`：弹幕内容关键字
    * `nobleLevel`：贵族等级
    * `fansLevel`：粉丝等级
2. 回调函数，其中：
    1. `barrageInfo`：弹幕信息，见上文。

### `hyExt.context.showActivityBadge()`

**【观众端专用】**互动通道扩展专用，显示图标红点。WEB的效果如下：

![WEB红点效果](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/sdk/activity-badge-web.png)

APP：

![APP红点效果](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/sdk/activity-badge-app.jpg)

例子：

```javascript
hyExt.context.showActivityBadge()
  .then(() => console.info('红点已显示'))
  .catch(err => console.warn('红点显示失败：', err))
```

### `hyExt.context.showToast(msg)`

显示一个通用的Toast样式提示。WEB的效果如下：

![WEB Toast效果](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/sdk/toast-web.png)

APP：

![APP Toast效果](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/sdk/toast-app.jpg)

例子：

```javascript
hyExt.context.showToast('我是提示')
  .then(() => console.info('toast已显示'))
  .catch(err => console.warn('toast显示失败：', err))
```

**注意：调用频次为1次/分钟。**

### `hyExt.context.getUserInfo()`

获取当前用户（观众或者主播）的用户信息，暂时只有用户昵称和头像，**需要用户授权后方能使用**。返回一个`Promise`，其中：

1. `userNick`：当前用户的昵称
2. `userAvatarUrl`：当前用户的头像地址

例子：

```javascript
hyExt.context.getUserInfo().then(({ userNick, userAvatarUrl }) => {
  hyExt.logger.info('用户昵称', userNick)
  hyExt.logger.info('用户头像地址', userAvatarUrl)
}).catch(err => {
  hyExt.logger.warn('获取用户信息失败', err)
})
```

## 日志相关

扩展SDK为扩展业务提供日志记录的API，例如：

```javascript
hyExt.logger.info('Hello world!')
```

### `hyExt.logger.debug(...args)`

记录DEBUG级别的日志。

### `hyExt.logger.info(...args)`

记录INFO级别的日志。

### `hyExt.logger.warn(...args)`

记录WARN级别的日志。

### `hyExt.logger.error(...args)`

记录ERROR级别的日志。

## 少量数据存储

虎牙扩展SDK为扩展开发者提供了少量数据的KV存储：

```javascript
// 主播端
hyExt.storage.setItem('key', val)
  .then(() => hyExt.storage.getKeys())
  .then(keys => {
    hyExt.logger.info('当前存储的key有', keys)
    return hyExt.storage.removeItem('key')
  })
  .then(() => {
    hyExt.logger.info('删除成功')
  })
  .catch(err => {
    hyExt.logger.warn('操作失败', err)
  })

// 主播端和观众端通用
hyExt.storage.getItem('key').then(val => {
  hyExt.logger.info('获取成功', val)
}).catch(err => {
  hyExt.logger.warn('获取失败', err)
})
```

### `hyExt.storage.getItem(key)`

获取一个键所存储的值，其中：

1. `key`：键

返回一个`Promise`。

### `hyExt.storage.setItem(key, val)`

**【主播端专用】**设置一个键对应的值，其中：

1. `key`：键
2. `val`：值

返回一个`Promise`。

### `hyExt.storage.getKeys()`

**【主播端专用】**获取存储中所有的键值的集合，返回一个`Promise`。

### `hyExt.storage.removeItem(key)`

**【主播端专用】**删除一个键对应的值，其中：

1. `key`：键

返回一个`Promise`。

## EBS相关

扩展需要使用SDK的API调用EBS后台服务，其他方式的请求网络一律被禁止：

```javascript
hyExt.requestEbs({
  header: { 'x-header', 'foo' },
  host: 'https://ebs.com',
  port: 80,
  path: '/path/to/service',
  httpMethod: 'POST',
  param: { 'a': 'b', 'c': 'd' },
  cookies: { 'e': 'f', 'g': 'h' }
}).then(({ res, msg, ebsResponse: { entity, status, header } }) => {
  console.info('收到EBS响应', entity, status, header)
})
```

### 前端错误码

上述的`res`字段表示错误码，包括前端错误码和后端错误码。前后端错误码分段：

1. `9001` - `9009`：前端错误码，例如用户取消登陆、用户拒绝授权等等。
2. 其他：后端错误码，具体细节请参考后端jce协议。

前端错误码：

1. `9001`：用户取消登陆。
2. `9002`：用户拒绝授权。
3. `9003`：调用超时
3. 待定。

### `requestEbs({ header, host, port, path, httpMethod, param, cookies }) => Promise({ res, msg, ebsResponse })`

方法，调用扩展EBS的接口**（需要授权）**，其中：

1. `header`：HTTP头
2. `host`：EBS主机名
3. `port`：EBS端口
4. `path`：EBS服务路径
3. `httpMethod`：HTTP方法
4. `param`：参数
5. `cookies`：cookies

返回一个`Promise`，其中：

1. `res`：调用成功为`0`，失败则不为`0`
2. `msg`：调用（成功/失败）信息
3. `ebsResponse`：EBS返回的结果，其中：
    1. `entity`：EBS的响应结果，用字符串表示
    2. `status`：请求EBS状态码
    3. `header`：请求EBS响应头

## 生命周期相关

扩展SDK为每个扩展生命周期提供了钩子供业务代码使用，例如：

```javascript
hyExt.onLoad(() => {
  hyExt.logger.info('loaded')
})
hyExt.onUnload(() => {
  hyExt.logger.info('unload')
})
hyExt.onEnterForeground(() => {
  hyExt.logger.info('enter foreground')
})
hyExt.onLeaveForeground(() => {
  hyExt.logger.info('leave foreground')
})
```

其中，可用的生命周期有：

1. `onLoad()`：扩展已加载，扩展业务代码可以做一些跟授权无关的初始化动作。
2. `onUnload()`：扩展由于某些原因被强制关闭，扩展业务代码可以在这个回调中做一些资源回收的动作。
3. `onEnterForeground`：扩展进入前台。
4. `onLeaveForeground`：扩展退出前台。

### `hyExt.onLoad(() => void)`

方法，设置扩展已加载的生命周期的回调函数。

### `hyExt.onUnload(() => void)`

方法，设置扩展被强制销毁之前的生命周期的回调函数。

### `hyExt.onEnterForeground(() => void)`

方法，设置扩展进入前台的生命周期的回调函数。

### `hyExt.onLeaveForeground(() => void)`

方法，设置扩展退出前台的生命周期的回调函数。