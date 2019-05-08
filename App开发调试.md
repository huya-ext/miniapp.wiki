# hyext教程
## 准备工作
### 获取AppID
### 移动端安装扩展开发专用App
### 安装node.js和npm
- 访问node.js官网（https://nodejs.org/en/download/）

<img src="media/15572306885666/15570443318278.jpg"  width=400px height=250px  />


- 点击下载，完成后一路点击安装，完成安装
- 在终端输入node -v会返回当前安装的node版本号，输入npm -v得到npm版本号

<img src="media/15572306885666/15570441594220.jpg"  width=300px height=60px  />


### 安装脚手架
- 在终端输入


```
npm i -g hyext 
```
完成扩展的脚手架安装




## hyext rn项目教程

**创建rn项目：**
本地创建新的rn项目

**下载rn项目：**
下载已有的项目代码到本地，安装hyext-rn-sdk使其能够运行

**更新rn项目：**
更新hyext-rn-sdk的版本

**运行rn项目：**
移动端扫码显示rn项目的运行结果

**上传rn项目：**
本地rn项目代码上传hyext开发者后台

### 创建rn项目步骤

- 从终端进入项目存放的路径

- 在终端输入

```
hyext init extDemo //extDemo为项目名称，可自行修改

```
- 选择一个依赖库

<img src="media/15572306885666/15570454929513.jpg"  width=500px height=80px  />


- 输入AppID

<img src="media/15572306885666/15570454337968.jpg"  width=500px height=15px  />

- 显示创建成功

<img src="media/15572306885666/15570486258556.jpg"  width=500px height=80px  />


### 下载rn项目步骤
- 下载rn项目代码
- 从终端进入下载代码的文件夹下，输入

```
hyext install <version>
```
- 完成hyext-rn-sdk的安装

### 更新rn项目步骤
- 从终端进入rn项目文件夹下，输入

```
hyext update
```
- node_modules里的hyext-rn-sdk更新为最新版本


### 运行rn项目步骤

- 从终端进入extDemo文件夹下，输入

```
hyext run dev
```
- 终端出现二维码

<img src="media/15572306885666/15572008208877.jpg"  width=400px height=370px  />

- 使用移动端安装的扩展开发专用App扫码，出现模拟调试器页面，模拟调试器页面的下半部分为extDemo项目中的react-native页面（初始项目中rn页面只显示Hello World!）

![](media/15572306885666/15572327998457.jpg)

### 上传rn项目步骤
- 从终端进入extDemo文件夹下，输入

```
hyext release
```
- extDemo文件夹出现一个App文件夹，可以压缩成zip上传hyext开发者后台



## 模拟调试器教程
### 模拟调试器界面教程
虎牙小程序模拟调试器界面如下图所示

![](media/15572306885666/15572106339477.jpg)

#### 模拟调试列表
列出了可以进行模拟调试的接口模块，选中该模块，在右边的模拟操作界面进行调试
#### 模拟操作界面
针对各个模块，可进行相应的数据设置和操作
#### rn页面
显示项目目录下App.js中实现的rn页面
#### 调试控制开关
进行调试控制和调试信息的显示，可以摇一下隐藏，再摇一下显示，包括热重载开关、远程调试开关、检查器开关、console开关
##### 热重载开关
开启或关闭热重载，开启热重载后修改App.js中代码，保存代码后rn页面自动更新为修改后的页面

![](media/15572306885666/15572123802764.jpg)

##### 远程调试开关
开启或关闭远程调试，开启远程调试后pc端浏览器打开调试页面
##### 检查器开关
开启或关闭检查器，检查器显示rn页面上控件的布局

![](media/15572306885666/15572119973265.jpg)

##### console开关
开启或关闭console窗口，开启后打开console窗口显示调试信。console窗口左上角的清除按钮可以清除显示内容，右下角的过滤按钮可以根据过滤条件输入框的内容显示过滤后的信息

![](media/15572306885666/15572307925334.jpg)

#### reload按钮
重新刷新整个rn页面

### 模拟调试教程

#### EBS请求
**功能：**
模拟EBS请求

**接口：** 
hyExt.requestEbs()

**使用方法：**
开启直接请求开发者服务器时，服务器返回JSON格式消息，如果端口是80，则使用http协议，否则使用https协议；关闭直接请求开发者服务器时，则返回右边编辑框中自定义JSON消息转换成的字符串

![](media/15572306885666/15572312947325.jpg)


#### 订阅
**功能：**
模拟订阅和取消订阅

**接口：** 
hyExt.context.getSubscribeInfo()

**使用方法：**
点击订阅主播和取消订阅模拟订阅行为，通过hyExt.context.getSubscribeInfo()监听是否订阅的结果

![](media/15572306885666/15572314775563.jpg)

![](media/15572306885666/15572315109346.jpg)

#### Observer
**功能：**
模拟监听后台发送的消息

**接口：** 
hyExt.observer.on()
hyExt.observer.off()

**使用方法：**
点击发送消息向后台发送编辑框中设置的消息。设置的消息必须为json格式，并且包含topic和message字段，topic为监听的事件名，message为消息内容

![](media/15572306885666/15572808992213.jpg)


#### 弹幕
**功能：**
模拟发送弹幕和监听弹幕

**接口：** 
hyExt.context.on('barrageSubmit',this._Callback)  hyExt.context.onBarrageChange()

**使用方法：**
点击发送弹幕发送编辑框中设置的弹幕消息；点击收到弹幕显示收到的上一条弹幕消息。弹幕消息必须为json格式，并且包含sendNick、content、senderGender、senderAvatarUrl字段，sendNick为发言者昵称，content为弹幕内容，senderGender为发言者性别，senderAvatarUrl为发言者头像url

![](media/15572306885666/15572815856547.jpg)

#### 礼物
**功能：**
模拟送礼和收礼

**接口：** 
hyExt.context.on('giftSubmit',this._Callback)
hyExt.context.onGiftChange()

**使用方法：**
点击发送礼物送出编辑框中设置的礼物消息；点击收到礼物显示收到的上一个礼物消息。礼物消息必须为json格式，并且包含sendNick、giftID、sendItemCount、sendItemComboHits、senderAvatarUrl字段，sendNick为送礼者昵称，giftID为礼物ID，sendItemCount为礼物数量，sendItemComboHits为连击数，senderAvatarUrl为送礼者头像url

![](media/15572306885666/15572815269821.jpg)

#### Storage
**功能：**
模拟少量数据key-value存储

**接口：** hyExt.storage.getItem()

**使用方法：**
点击存储KV，存储编辑框中设置的key-value值；通过hyExt.storage.getItem()获取对应key的value值。设置的kv值必须为json格式，并且包含key、value字段，key为存储的键，必须为string格式，value为存储的值，可以为任意json格式内容

![](media/15572306885666/15572320967127.jpg)

#### 用户信息
**功能：**
获取用户昵称和头像url

**接口：** hyExt.context.getUserInfo()

**使用方法：**
编辑框中设置用户昵称和头像url，通过hyExt.context.getUserInfo()获取户昵称和头像url消息。设置的消息必须为json格式，并且包含userNick、userAvatarUrl字段，userNick为用户昵称，userAvatarUrl为用户头像url，userNick、userAvatarUrl都必须为string格式

![](media/15572306885666/15572814701593.jpg)






















