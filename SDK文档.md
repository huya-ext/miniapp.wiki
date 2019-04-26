# 前端扩展SDK接口

## 伪代码

```javascript
var hyExt = {
  observer: {
    on: (topic, message => void) => void,
    off: (topic, onFunc) => void
  },
  context: {
    on: (topic, message => void) => void,
    off: (topic, onFunc) => void,
    // 订阅相关
    leadSubscribe: () => Promise(),
    getSubscribeInfo: () => Promise(isSubscribed),
    getSubscriberSummary: () => Promise(subscriberSummary),
    onSubscriberChange: (options, subscriberInfo => void) => void,
    // 礼物相关
    leadGift: () => Promise(),
    onGiftChange: (options, giftInfo => void) => void,
    // 弹幕相关
    leadBarrage: () => Promise(),
    onBarrageChange: (options, barrageInfo => void) => void,
    // 通用ui
    showActivityBadge: () => Promise(),
    showToast: msg => Promise()
  },
  logger: {
    debug: (...args) => void,
    info: (...args) => void,
    warn: (...args) => void,
    error: (...args) => void
  },
  storage: {
    getItem: key => Promise(obj),
    setItem: (key, value) => Promise()
  },
  requestEbs: ({ header, host, port, path, httpMethod, param, cookies }) => Promise({ res, msg }),
  onLoad: (() => void) => void,
  onUnload: (() => void) => void,
  onEnterForeground: (() => void) => void,
  onLeaveForeground: (() => void) => void
}
```
