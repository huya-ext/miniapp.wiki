# 简介
虎牙小程序平台为App小程序开发提供了独立的[模拟调试器工具](https://github.com/huya-ext/miniapp/wiki/DownloadApp)，该环境提供完整的SDK功能，包括API接口和消息通道，返回的数据可以由开发者自行模拟。

# 模拟调试器界面教程
使用虎牙小程序开发者app扫码可以打开虎牙小程序模拟调试器。模拟调试器界面如下图所示:

![](media/15572306885666/15572106339477.jpg)

## 模拟调试列表
列出了可以进行模拟调试的接口模块，选中该模块，在右边的模拟操作界面进行调试
## 模拟操作界面
针对各个模块，可进行相应的数据设置和操作
## rn页面
显示项目目录下App.js中实现的rn页面
## 调试控制开关
进行调试控制和调试信息的显示，可以摇一下隐藏，再摇一下显示，包括热重载开关、远程调试开关、检查器开关、console开关
#### 热重载开关
开启或关闭热重载，开启热重载后修改App.js中代码，保存代码后rn页面自动更新为修改后的页面

![](media/15572306885666/15572123802764.jpg)

#### 远程调试开关
开启或关闭远程调试，开启远程调试后pc端浏览器打开调试页面
#### 检查器开关
开启或关闭检查器，检查器显示rn页面上控件的布局

![](media/15572306885666/15572119973265.jpg)

#### console开关
开启或关闭console窗口，开启后打开console窗口显示调试信。console窗口左上角的清除按钮可以清除显示内容，右下角的过滤按钮可以根据过滤条件输入框的内容显示过滤后的信息

![](media/15572306885666/15572307925334.jpg)

## reload按钮
重新刷新整个rn页面

# 模拟调试教程
模拟调试器提供完整的SDK功能，调用SDK的API时，涉及到直播间或者扩展后台的行为，有以下功能模拟实现：
- EBS请求
- 订阅
- Observer
- 弹幕
- 礼物
- Storage
- 用户信息

## EBS请求
**功能：**
模拟EBS请求

**接口：** 
hyExt.requestEbs()

**使用方法：**

模拟器支持直接请求开发者服务器和使用自定义模拟数据，开发者服务器返回数据和自定义模拟数据必须是JSON格式。请求开发者服务器时默认使用https协议，关闭https开关后使用http协议。**如果小程序加载完就发送ebs请求，关闭https开关后需要reload才生效**

开发者服务器可能需要JWT，调试环境请求开发者服务器时默认不会携带JWT，开发者可以通过header参数携带模拟JWT，key必须使用authorization，header如下：

```
header:{
  authorization:'ejioalkjeofjlekfjaioejfalkhgjeo'
}
```

![](media/15572306885666/15586010385636.jpg)



## 订阅
**功能：**
模拟订阅和取消订阅

**接口：** 
hyExt.context.getSubscribeInfo()

**使用方法：**
点击订阅主播和取消订阅模拟订阅行为，通过hyExt.context.getSubscribeInfo()监听是否订阅的结果

![](media/15572306885666/15572314775563.jpg)

![](media/15572306885666/15572315109346.jpg)

## Observer
**功能：**
模拟监听后台发送的消息

**接口：** 
hyExt.observer.on()
hyExt.observer.off()

**使用方法：**
点击发送消息向后台发送编辑框中设置的消息。设置的消息必须为json格式，并且包含topic和message字段，topic为监听的事件名，message为消息内容

![](media/15572306885666/15572808992213.jpg)


## 弹幕
**功能：**
模拟发送弹幕和监听弹幕

**接口：** 
hyExt.context.on('barrageSubmit',this._Callback)  hyExt.context.onBarrageChange()

**使用方法：**
点击发送弹幕发送编辑框中设置的弹幕消息；点击收到弹幕显示收到的上一条弹幕消息。弹幕消息必须为json格式，并且包含sendNick、content、senderGender、senderAvatarUrl字段，sendNick为发言者昵称，content为弹幕内容，senderGender为发言者性别，senderAvatarUrl为发言者头像url

![](media/15572306885666/15572815856547.jpg)

## 礼物
**功能：**
模拟送礼和收礼

**接口：** 
hyExt.context.on('giftSubmit',this._Callback)
hyExt.context.onGiftChange()

**使用方法：**
点击发送礼物送出编辑框中设置的礼物消息；点击收到礼物显示收到的上一个礼物消息。礼物消息必须为json格式，并且包含sendNick、giftID、sendItemCount、sendItemComboHits、senderAvatarUrl字段，sendNick为送礼者昵称，giftID为礼物ID，sendItemCount为礼物数量，sendItemComboHits为连击数，senderAvatarUrl为送礼者头像url

![](media/15572306885666/15572815269821.jpg)

## Storage
**功能：**
模拟少量数据key-value存储

**接口：** hyExt.storage.getItem()

**使用方法：**
点击存储KV，存储编辑框中设置的key-value值；通过hyExt.storage.getItem()获取对应key的value值。设置的kv值必须为json格式，并且包含key、value字段，key为存储的键，必须为string格式，value为存储的值，可以为任意json格式内容

![](media/15572306885666/15572320967127.jpg)

## 用户信息
**功能：**
获取用户昵称和头像url

**接口：** hyExt.context.getUserInfo()

**使用方法：**
编辑框中设置用户昵称和头像url，通过hyExt.context.getUserInfo()获取户昵称和头像url消息。设置的消息必须为json格式，并且包含userNick、userAvatarUrl字段，userNick为用户昵称，userAvatarUrl为用户头像url，userNick、userAvatarUrl都必须为string格式

![](media/15572306885666/15572814701593.jpg)




















