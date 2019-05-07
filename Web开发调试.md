# 简介

虎牙小程序平台为Web小程序开发提供了独立的线上开发环境，该环境：

> - 完全独立于虎牙平台，不需要使用真实的用户在虎牙直播平台开播
> - 提供完整的SDK功能，包括API接口和消息通道，返回的数据可以由开发者自行模拟

# 入门

在浏览器中输入虎牙小程序平台线上[开发环境](http://hyext.msstatic.com/hy-ext-comp/1.1.0/dev/index.html)：

![001](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/web/001.png)

注意：考虑到需要调试的页面一般是本地页面，可能缺少HTTPS支持，建议使用HTTP协议打开开发环境。

开发环境分成三个部分：

1. 左上角为宿主区，包括一些用户、主播、小程序还有模拟宿主行为的操作，例如订阅、送礼和发言等
2. 左下角为小程序信息区，包括小程序的Uuid、名称、图标、域名、类型和路径，还有小程序相关的模拟功能，例如存储和消息等
3. 右边为模拟直播间区，可以比较直观地查看小程序在直播间的行为

要在开发工具中显示小程序，首先需要在本地使用[开发工具](https://github.com/huya-ext/miniapp/wiki/%E8%84%9A%E6%89%8B%E6%9E%B6)创建一个小程序，执行`hyext run dev`，假设页面运行的地址是`http://localhost:8080`。

然后单击左上角宿主区小程序列表的“+”号：

![002](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/web/002.png)

单击后会生成一个小程序：

![003](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/web/003.png)

下方小程序信息区会显示缺省的信息：

![004](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/web/004.png)

其中：

* 小程序Uuid为随机指定，不能修改
* 小程序名称、小程序图标可以随意修改
* 小程序域名填入上述地址的域名，例如`http://localhost:8080`
* 选择小程序类型（目前只有一种）
* 小程序路径填入上述地址的路径，例如`/`

单击“修改”按钮，该小程序的信息就保存好了

# 调试
## 调用小程序后台接口
## 消息监听
## 订阅
## 礼物
## 弹幕
## 存储
## 通用UI接口
## 用户