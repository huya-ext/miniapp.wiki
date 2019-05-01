# 前端扩展SDK接口

## 接口概述

| 模块 | 接口名 | 说明 |
| - | - | - |
| [扩展消息](#user-content-扩展消息) | [hyExt.observer.on](#user-content-hyextobserveron) | 监听扩展消息 |
| | hyExt.observer.off | 取消监听扩展消息 |
| | hyExt.observer.emit | 【主播】触发扩展消息 |
| 宿主（消息） | hyExt.context.on | 监听宿主消息 |
| | hyExt.context.off | 取消监听宿主消息 |
| 宿主（订阅） | hyExt.context.leadSubscribe | 【观众】发起订阅 |
| | hyExt.context.getSubscribeInfo | 【观众】获取当前观众是否已订阅 |
| | hyExt.context.getSubscriberSummary | 【主播】获取当前主播的订阅概况 |
| | hyExt.context.onSubscriberChange | 【主播】监听订阅变化消息 |
| 宿主（礼物） | hyExt.context.leadGift | 【观众】发起送礼引导 |
| | hyExt.context.onGiftChange | 监听礼物变化消息 |
| 宿主（弹幕） | hyExt.context.leadBarrage | 【观众】发起发言引导 |
| | hyExt.context.onBarrageChange | 监听弹幕变化消息 |
| 宿主（UI） | hyExt.context.showActivityBadge | 显示互动通道红点 |
| | hyExt.context.showToast | 显示Toast提示 |
| 宿主（用户） | hyExt.context.getUserInfo | 获取用户信息 |
| 日志 | hyExt.logger.debug | 记录DEBUG级别日志 |
| | hyExt.logger.info | 记录INFO级别日志 |
| | hyExt.logger.warn | 记录WARN级别日志 |
| | hyExt.logger.error | 记录ERROR级别日志 |
| 存储 | hyExt.storage.getItem | 获取值 |
| | hyExt.storage.setItem | 【主播】设置值 |
| | hyExt.storage.getKeys | 【主播】获取键的集合 |
| | hyExt.storage.removeItem | 【主播】删除值 |
| 代理 | hyExt.requestEbs | 调用网络（扩展后台） |
| 生命周期 | hyExt.onLoad | 监听load消息 |
| | hyExt.onUnload | 监听unload消息 |
| | hyExt.onEnterForeground | 监听进入前台消息 |
| | hyExt.onLeaveForeground | 监听退出前台消息 |

## 扩展消息

> - 扩展SDK为扩展业务提供了一套消息通道，供扩展后台给扩展前端推送消息。

### hyExt.observer.on

> - 监听扩展级的自定义消息
> - 主播端和观众端通用
> - 消息内容会使用`JSON.parse()`对原始消息内容进行反序列化

#### 例子

```javascript
hyExt.observer.on('foo', message => {
  hyExt.logger.info('收到扩展后台推送过来的消息', message)
})
```

#### 参数

| 参数名称 | 类型 | 备注 |
| - | - | - |
| topic | String | 消息名，由扩展自行定义 |
| callback | Function | 回调函数，其中`message`参数，表示消息内容 |

#### 返回

无













-------------

### `hyExt.observer.off(topic, onFunc)`

方法，取消监听，其中：

1. `topic`：取消监听的事件名。
2. `onFunc`：调用`huyaExt.observer.on()`时传入的函数的引用。

### `hyExt.context.emit(topic, message)`

**【主播端专用】**主播端发起消息广播，其中：

1. `topic`：消息名
2. `message`：消息内容

例子：

```javascript
// 观众端
hyExt.observer.on('test', msg => {
  hyExt.logger.info('收到扩展后台推送过来的消息')
})

// 主播端
hyExt.observer.emit('test', 'msg')
```

## 宿主（上下文）相关

除了扩展业务自定义的消息，扩展SDK还会使用另一个消息通道通知扩展业务宿主（直播间）的一些状态变化，例如：

3. `subscribeSubmit`：订阅状态变化
5. `giftSubmit`：当前观众送礼成功
7. `barrageSubmit`：当前观众发送弹幕成功

扩展业务代码可以监听到以上这些消息（TODO：消息权限），例如：

```javascript
hyExt.context.on('subscribeSubmit', isSubscribed => {
  hyExt.logger.info('subscribeSubmit', isSubscribed)
})
```

考虑到性能和安全性等问题，其中监听全局礼物和弹幕的消息使用另外两个方法：`onGiftChange()`和`onBarrageChange()`方法来监听，其中接受两个参数：

1. `options`：表示监听的过滤条件，多个条件之间是**与**的关系。其中通用的有：
    1. `sendNick`：根据观众昵称进行过滤
2. `cb`：消息处理函数。

**注意：多次调用这两个方法只会保留最后一个消息处理函数能获取到消息。**

**注意：以下API有某些是主播端专用，有某些是观众端专用，有某些是通用的。**

### `hyExt.context.on(topic, message => void)`

**【通用】**监听宿主（直播间）消息，其中：

1. `topic`：消息名
2. 回调函数，其中：
    1. `message`：消息内容

### `hyExt.context.leadSubscribe()`

**【观众端专用】**发起端上的订阅引导，需要与监听宿主的`subscribeSubmit`消息配合使用：

```javascript
// 弹出端上的订阅引导UI
hyExt.context.leadSubscribe().then(() => {
  // 使用端上的事件监听获取订阅结果
  hyExt.context.on('subscribeSubmit', isSubscribed => {...})
}).catch(err => {
  hyExt.logger.warn('引导失败')
})
```

返回一个`Promise`：

1. 当成功调起引导UI时`resolve`。
2. 调用该之后用户没完成交互的情况下，再次调用该API时`reject`。

### `hyExt.context.getSubscribeInfo()`

**【观众端专用】**获取当前观众是否订阅了当前主播：

```javascript
hyExt.context.getSubscribeInfo().then(isSubscribed => {
  console.info(isSubscribed)    // 订阅了当前直播间为true，否则为false
})
```

### `hyExt.context.getSubscriberSummary()`

**【主播端专用】**获取当前主播的订阅者的情况：

```javascript
hyExt.context.getSubscriberSummary().then(subscriberSummary => {
  console.info(subscriberSummary)   // 订阅了当前直播间的订阅者的信息
})
```

其中`subscriberSummary`的结构为：

* `subscribeList`：订阅者列表，其中每一项的结构：
    * `userNick`：用户昵称

### `hyExt.context.onSubscriberChange(options, subscriberInfo => void)`

**【主播端专用】**监听订阅者变化，其中：

1. `options`：过滤条件，其中：
    * `userNick`：根据用户昵称进行过滤
2. 回调函数，其中：
    1. `subscriberInfo`：订阅者的信息，其中：
        * `subscribeList`：订阅者列表，结构见上文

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