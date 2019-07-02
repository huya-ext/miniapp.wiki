# 前端小程序SDK接口

## 当前版本

* WEB：[https://hyext.msstatic.com/hy-ext/1.2.0/hy-ext-web.js](https://hyext.msstatic.com/hy-ext/1.2.0/hy-ext-web.js)
* PC：[https://hyext.msstatic.com/hy-ext/1.2.0/hy-ext-pc.js](https://hyext.msstatic.com/hy-ext/1.2.0/hy-ext-pc.js)

## 接口概述

| 类型 | 模块 | 接口名 | 说明 |
| - | - | - | - |
| 基础 | 生命周期 | [hyExt.onLoad](./hyExt.onLoad) | 监听load消息 |
| | |[hyExt.onUnload](./hyExt.onUnload) | 监听unload消息 |
| | |[hyExt.onEnterForeground](./hyExt.onEnterForeground) | 监听进入前台消息 |
| | |[hyExt.onLeaveForeground](./hyExt.onLeaveForeground) | 监听退出前台消息 |
| | 日志 | hyExt.logger.debug | 记录DEBUG级别日志 |
| | | hyExt.logger.info | 记录INFO级别日志 |
| | | hyExt.logger.warn | 记录WARN级别日志 |
| | | hyExt.logger.error | 记录ERROR级别日志 |
| 直播间 | 宿主（事件消息） | [hyExt.context.on](./hyExt.context.on) | 监听宿主事件消息 |
| | | [hyExt.context.off](./hyExt.context.off) | 取消监听宿主消息 |
| | 宿主（订阅） | [hyExt.context.leadSubscribe](./hyExt.context.leadSubscribe) | 【观众】发起订阅 |
| | | [hyExt.context.getSubscribeInfo](./hyExt.context.getSubscribeInfo) | 【观众】获取当前观众是否已订阅 |
| | | [hyExt.context.getSubscriberSummary](./hyExt.context.getSubscriberSummary) | 【主播】获取当前主播的订阅概况 |
| | | [hyExt.context.onSubscriberChange](./hyExt.context.onSubscriberChange) | 【主播】监听订阅变化消息 |
| | | [hyExt.context.offSubscriberChange](./hyExt.context.offSubscriberChange) | 【主播】取消监听订阅变化消息 |
| | 宿主（礼物） | [hyExt.context.leadGift](./hyExt.context.leadGift) | 【观众】发起送礼引导 |
| | | [hyExt.context.onGiftChange](./hyExt.context.onGiftChange) | 监听礼物变化消息 |
| | | [hyExt.context.offGiftChange](./hyExt.context.offGiftChange) | 取消监听礼物变化消息 |
| | 宿主（弹幕） | [hyExt.context.leadBarrage](./hyExt.context.leadBarrage) | 【观众】发起发言引导 |
| | | [hyExt.context.onBarrageChange](./hyExt.context.onBarrageChange) | 监听弹幕变化消息 |
| | | [hyExt.context.offBarrageChange](./hyExt.context.offBarrageChange) | 取消监听弹幕变化消息 |
| | 宿主（UI） | [hyExt.context.showActivityBadge](./hyExt.context.showActivityBadge) | 【观众】显示互动通道红点 |
| | | [hyExt.context.showToast](./hyExt.context.showToast) | 显示Toast提示 |
| | 宿主（用户） | [hyExt.context.getUserInfo](./hyExt.context.getUserInfo) | 获取用户信息 |
| | 宿主（直播间） | [hyExt.context.getLiveInfo](./hyExt.context.getLiveInfo) | 获取直播间信息 |
| | | [hyExt.context.getWeekRank](./hyExt.context.getWeekRank) | 获取周贡榜 |
| | | [hyExt.context.getFansRank](./hyExt.context.getFansRank) | 获取粉丝榜 |
| | | [hyExt.context.getVip](./hyExt.context.getVip) | 获取贵宾 |
| 开发 | 小程序消息 | [hyExt.observer.on](./hyExt.observer.on) | 监听小程序消息 |
| | | [hyExt.observer.off](./hyExt.observer.off) | 取消监听小程序消息 |
| | | [hyExt.observer.emit](./hyExt.observer.emit) | 【主播】触发小程序消息 |
| | 存储 | [hyExt.storage.getItem](./hyExt.storage.getItem) | 获取值 |
| | | [hyExt.storage.setItem](./hyExt.storage.setItem) | 【主播】设置值 |
| | | [hyExt.storage.getKeys](./hyExt.storage.getKeys) | 【主播】获取键的集合 |
| | | [hyExt.storage.removeItem](./hyExt.storage.removeItem) | 【主播】删除值 |
| | 网络 | [hyExt.requestEbs](./hyExt.requestEbs) | 发起网络请求 |
| | 直播流 | [hyExt.stream.addZone](./hyExt.stream.addZone) | 【主播】创建映射区域 |
| | | [hyExt.stream.removeZone](./hyExt.stream.removeZone) | 【主播】删除映射区域 |
