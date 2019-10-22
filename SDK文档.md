# 前端小程序SDK接口

## 当前版本

* WEB：[https://hyext.msstatic.com/hy-ext/1.4.0/hy-ext-web.js](https://hyext.msstatic.com/hy-ext/1.3.0/hy-ext-web.js)
* PC：[https://hyext.msstatic.com/hy-ext/1.4.0/hy-ext-pc.js](https://hyext.msstatic.com/hy-ext/1.3.0/hy-ext-pc.js)
* 虎牙直播APP：[https://www.npmjs.com/package/hyext-rn-sdk](https://www.npmjs.com/package/hyext-rn-sdk)
* 虎牙助手APP：[https://www.npmjs.com/package/hyliveext-rn-sdk](https://www.npmjs.com/package/hyliveext-rn-sdk)

## 端上版本支持情况

| 版本 | 虎牙直播WEB端 | 虎牙直播APP | 虎牙助手（APP） | 虎牙PC开播端 | 虎牙PC观众端 |
| - | - | - | - | - | - |
| 1.4.0 | 已支持 | 7.4.5 | 不支持 | 4.9.0 | 不支持 |
| 1.3.0 | 已支持 | 7.2.0 | 3.5.0 | 4.7.0 | 不支持 |
| 1.2.0 | 已支持 | 7.1.0 | 3.4.6 | 4.5.3 | 不支持 |

## 接口概述

| 类型 | 模块 | 接口名 | 说明 |
| - | - | - | - |
| 基础 | 生命周期 | [hyExt.onLoad](./hyExt.onLoad) | 监听load消息 |
| | |[hyExt.onEnterForeground](./hyExt.onEnterForeground) | 监听进入前台消息 |
| | |[hyExt.onLeaveForeground](./hyExt.onLeaveForeground) | 监听退出前台消息 |
| | 日志 | hyExt.logger.debug | 记录DEBUG级别日志 |
| | | hyExt.logger.info | 记录INFO级别日志 |
| | | hyExt.logger.warn | 记录WARN级别日志 |
| | | hyExt.logger.error | 记录ERROR级别日志 |
| 直播间宿主 | 事件 | [hyExt.context.on](./hyExt.context.on) | 监听当前用户发生的事件 |
| | | [hyExt.context.off](./hyExt.context.off) | 取消监听当前用户发生的事件 |
| | 订阅 | [hyExt.context.leadSubscribe](./hyExt.context.leadSubscribe) |【观众端】发起订阅 |
| | | [hyExt.context.getSubscribeInfo](./hyExt.context.getSubscribeInfo) |【观众端】获取当前观众是否已订阅 |
| | | [hyExt.context.getSubscriberSummary](./hyExt.context.getSubscriberSummary) |【主播端】获取当前主播的订阅概况 |
| | | [hyExt.context.onSubscriberChange](./hyExt.context.onSubscriberChange) |【主播端】监听订阅变化消息 |
| | | [hyExt.context.offSubscriberChange](./hyExt.context.offSubscriberChange) |【主播端】取消监听订阅变化消息 |
| | 礼物 | [hyExt.context.leadGift](./hyExt.context.leadGift) |【观众端】发起送礼引导 |
| | | [hyExt.context.onGiftChange](./hyExt.context.onGiftChange) | 监听礼物变化消息 |
| | | [hyExt.context.offGiftChange](./hyExt.context.offGiftChange) | 取消监听礼物变化消息 |
| | | [hyExt.context.getGiftConf](./hyExt.context.getGiftConf) | 获取直播间礼物配置 |
| | | [hyExt.context.sendGift](./hyExt.context.sendGift) |【观众端】指定礼物送礼 |
| | 弹幕 | [hyExt.context.leadBarrage](./hyExt.context.leadBarrage) |【观众端】发起发言引导 |
| | | [hyExt.context.onBarrageChange](./hyExt.context.onBarrageChange) | 监听弹幕变化消息 |
| | | [hyExt.context.offBarrageChange](./hyExt.context.offBarrageChange) | 取消监听弹幕变化消息 |
| | UI | [hyExt.context.showActivityBadge](./hyExt.context.showActivityBadge) |【观众端】显示互动通道红点 |
| | | [hyExt.context.showToast](./hyExt.context.showToast) | 显示Toast提示 |
| | 用户 | [hyExt.context.getUserInfo](./hyExt.context.getUserInfo) | 获取用户信息 |
| | 直播间 | [hyExt.context.getLiveInfo](./hyExt.context.getLiveInfo) | 获取直播间信息 |
| | | [hyExt.context.getWeekRank](./hyExt.context.getWeekRank) | 获取周贡榜 |
| | | [hyExt.context.getFansRank](./hyExt.context.getFansRank) | 获取粉丝榜 |
| | | [hyExt.context.getVip](./hyExt.context.getVip) | 获取贵宾 |
| | | [hyExt.context.getStreamerInfo](./hyExt.context.getStreamerInfo) | 获取主播信息 |
| 小程序 | 消息 | [hyExt.observer.on](./hyExt.observer.on) | 监听小程序消息 |
| | | [hyExt.observer.off](./hyExt.observer.off) | 取消监听小程序消息 |
| | | [hyExt.observer.emit](./hyExt.observer.emit) |【主播端】触发小程序消息 |
| | 存储 | [hyExt.storage.getItem](./hyExt.storage.getItem) | 获取值 |
| | | [hyExt.storage.setItem](./hyExt.storage.setItem) |【主播端】设置值 |
| | | [hyExt.storage.getKeys](./hyExt.storage.getKeys) |【主播端】获取键的集合 |
| | | [hyExt.storage.removeItem](./hyExt.storage.removeItem) |【主播端】删除值 |
| | 网络 | [hyExt.requestEbs](./hyExt.requestEbs) | 发起网络请求（已废弃，请使用[request](./hyExt.request)接口） |
| | | [hyExt.request](./hyExt.request) | 发起网络请求 |
| | 文件 | [hyExt.fs.uploadImg](./hyExt.fs.uploadImg) | 上传图片 |
| | 白板 | [hyExt.stream.addZone](./hyExt.stream.addZone) |【主播端】创建白板 |
| | | [hyExt.stream.removeZone](./hyExt.stream.removeZone) |【主播端】删除白板 |
| 控制 | 小程序入口 | [hyExt.action.showEntrance](./hyExt.action.showEntrance) | 【主播端】显示观众端小程序入口 |
| | | [hyExt.action.closeEntrance](./hyExt.action.closeEntrance) | 【主播端】隐藏观众端小程序入口 |
