# 简介

虎牙小程序平台为Web小程序开发提供了独立的线上开发环境，该环境：

> - 完全独立于虎牙平台，不需要使用真实的用户在虎牙直播平台开播。
> - 提供完整的SDK功能，包括API接口和消息通道，返回的数据可以由开发者自行模拟。

# 入门

在浏览器中输入虎牙小程序平台线上[开发环境](http://hyext.msstatic.com/hy-ext-comp/1.2.0/dev/index.html)：

![001](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/web/001.png)

注意：考虑到需要调试的页面一般是本地页面，可能缺少HTTPS支持，建议使用HTTP协议打开开发环境。

开发环境分成三个部分：

1. 左上角为宿主区，包括一些用户、主播、小程序还有模拟宿主行为的操作，例如订阅、送礼和发言等。
2. 左下角为小程序信息区，包括小程序的Uuid、名称、图标、域名、类型和路径，还有小程序相关的模拟功能，例如存储和消息等。
3. 右边为模拟直播间区，可以比较直观地查看小程序在直播间的行为。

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
* 授权token，如果您的小程序后台校验了平台提供的token，在此处填入一个可以校验通过的字符串

单击“修改”按钮，该小程序的信息就保存好了。单击左上方的“预览”按钮，页面刷新：

![005](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/web/005.png)

在模拟的播放器下方出现一个图标：

![006](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/web/006.png)

这个图标是“活动通道组件”小程序的表现形式之一，根据业务的发展，后续虎牙小程序平台会退出更多的表现形式。

由于演示的需要，把小程序的域名和路径修改为SDK提供的[demo页面](https://hyext.msstatic.com/hy-ext/1.2.0/dev/web.html)继续演示。重新输入小程序域名和路径，单击“修改”按钮，小程序信息修改完成。接着单击“预览”按钮，刷新页面。

单击图标，弹出一个面板：

![007](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/web/007.png)

这样，小程序就可以运行在Web开发环境中了。

# 调试

Web开发环境提供完整的SDK功能，调用SDK的API时，涉及到直播间或许小程序后台的行为，有以下的处理方法：

* 涉及宿主信息（例如当前用户、主播等），在左上方的宿主区进行输入。
* 涉及宿主能力（例如订阅、通用UI接口等），使用提示的方式表示调用宿主能力成功。
* 涉及宿主消息（例如礼物、弹幕等），提供UI进行消息的模拟，例如模拟一个用户送礼或者发言等。
* 涉及其他SDK功能（例如代理、存储等），提供本地模拟的方式实现。

## 宿主信息

左上方的宿主区提供了几个关于当前宿主（直播间）信息的字段，包括：

* 当前用户是否登录。
* 当前用户是否是当前直播间的主播。
* 当前用户是否订阅了当前直播间。
* 当前直播间的主播昵称。

可以根据自己的需求调整这些字段的值，调整完毕之后单击“预览”按钮，页面刷新生效。

## 授权

当业务涉及到授权时候，开发工具会按一下流程进行。先以未登陆的情况为例，首先，按线上的流程在右下方弹出授权框：

![008](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/web/008.png)

单击“允许”按钮，弹出模拟登陆框：

![009](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/web/009.png)

单击“Cancel”按钮，相当于用户取消登陆，然后业务的代码就会收到SDK返回“用户取消登陆”的错误。单击“OK”按钮，相当于用户成功登陆，页面自动刷新，之后自动完成授权。刷新后左上方“是否登陆”的状态自动切换成“已登录”的状态：

![010](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/web/010.png)

单击小程序图标，弹出面板，继续之前的操作，SDK直接返回结果，这样就完成了未登陆状态的模拟授权交互。

现在考虑已登录的情况。保持登陆状态，刷新页面，继续之前的操作，开发工具会弹出授权状态框：

![011](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/web/011.png)

可以单击“已授权”按钮或者“未授权”按钮模拟后台服务返回当前用户对当前小程序的授权结果，以便模拟线上的各种情况。接下来，我们具体考虑SDK不同接口的调试方法。

## 调用小程序后台接口

调用小程序后台接口先会走上述授权的过程，当确认授权后，开发工具会自动弹出模拟代理服务返回的对话框：

![012](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/web/012.png)

对话框分成两个标签页。第一个页是当前请求的信息和模拟返回的输入，包括：

* 信息包括调用SDK接口时传入的参数，包括HTTP头、主机名、端口、路径等，方便开发者了解当前调用的是哪个小程序后台接口
* 模拟输入包括：
    * 响应HTTP头：使用JSON字符串输入
    * 响应状态码：HTTP状态码，例如200
    * 响应内容：字符串
* 如果希望直接调用小程序后台，启用“直接发送到EBS”，这时候会直接使用浏览器发送AJAX请求**（小程序服务需要支持[CORS](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Access_control_CORS)，否则会出现跨域问题）**

根据调用的参数完成模拟输入后，单击“OK”按钮，SDK就能返回开发者输入的模拟数据或者返回直接调用（通过浏览器）小程序后台返回的数据。

**注意：由于并不能使用JSONP等方式，所以小程序后台服务需要支持CORS。**

如果使用“自定义token”模拟授权token的下发，需要为CORS做特殊的配置，以express为例：

```javascript
// Enable CORS from client-side
app.use(function (req, res, next) {
  res.header("Access-Control-Allow-Origin", "*");
  res.header("Access-Control-Allow-Methods", "PUT, GET, POST, DELETE, OPTIONS");
  res.header("Access-Control-Allow-Headers", "Origin, X-Requested-With, Content-Type, Accept, Authorization, Access-Control-Allow-Credentials");
  res.header("Access-Control-Allow-Credentials", "true");
  if (req.method == "OPTIONS") {
    res.send(200);
  }
  else {
    next();
  }
});
```

具体可以参考[这里](https://www.jianshu.com/p/2f264dac6f32)。

完成输入后，单击“保存到缓存”可以把当前输入的内容保存到第二个标签页中：

![013](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/web/013.png)

对于每个缓存的操作，有以下几种：

1. 第一个按钮是“应用到当前”，可以把缓存的内容重新填入第一个标签页的对应字段中。
2. 第二个按钮是“直接发送”，直接以缓存的内容作为SDK的返回，单击之后对话框也会自动关闭。
3. 第三个按钮是“删除”，从缓存中删除对应的内容。

宿主的消息、礼物、发言模拟都有类似的缓存功能，下面就不赘述了。

## 消息监听

消息监听的模拟通过左下方小程序区的“消息”按钮提供。单击“消息”按钮，弹出模拟小程序消息的对话框：

![014](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/web/014.png)

消息对话框的输入部分包括以下几个字段：

* 事件名：消息的事件名
* 事件内容：消息的内容

输入完毕后，单击“OK”按钮，对应小程序上的SDK会触发对应的小程序消息。

## 订阅

模拟订阅比较简单。首先，初始的订阅状态通过左上方的“是否订阅”的状态决定。开发工具提供了两个按钮模拟直播间的订阅情况，方便开发者模拟用户订阅和取消订阅当前直播间。单击这两个按钮，SDK会收到对应的消息。

SDK引导订阅的接口会以线上的形式提供交互：

![015](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/web/015.png)

单击“去订阅”按钮，再调用获取订阅状态的接口会返回已订阅状态。

## 礼物

小程序调用SDK的引导送礼接口，会以线上的形式提供交互：

![016](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/web/016.png)

单击“去送礼”按钮，开发工具会弹出模拟送礼的对话框：

![017](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/web/017.png)

模拟送礼的输入部分包括：

* 是否本人送礼：这个关系到宿主的本人送礼消息是否触发
* 送礼人的昵称
* 送礼人头像地址
* 礼物名称
* 礼物数量
* 礼物连击数

单击“OK”按钮，如果之前有监听过宿主的当前用户送礼消息或者监听直播间的送礼情况（送礼信息符合过滤条件），SDK会收到对应的消息并传递给小程序的业务逻辑。

开发工具还在左上方宿主区提供了独立的“模拟礼物”按钮打开这个模拟送礼对话框，开发者可以根据自己的需要随时模拟礼物消息。

## 弹幕

小程序调用SDK的引导发言接口，会以线上的形式提供交互：

![018](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/web/018.png)

单击“去发言”按钮，开发工具会弹出模拟发言的对话框：

![019](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/web/019.png)

模拟发言的输入部分包括：

* 是否本人发言：这个关系到宿主的本人发言消息是否触发
* 发言人的昵称
* 发言人的头像地址
* 发言人的性别
* 发言人的贵族等级
* 发言人的粉丝等级
* 发言内容

单击“OK”按钮，如果之前有监听过宿主的当前用户发言消息或者监听直播间的发言情况（发言信息符合过滤条件），SDK会收到对应的消息并传递给小程序的业务逻辑。

开发工具还在左上方宿主区提供了独立的“模拟发言”按钮打开这个模拟发言对话框，开发者可以根据自己的需要随时模拟发言消息。

## 存储

开发工具以本地session存储形式提供了对应的接口进行模拟。点击左下方小程序区的“存储”按钮，弹出模拟存储的对话框：

![020](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/web/020.png)

对话框分成两部分：

1. 上面的部分可以输入KEY和VALUE设置新的键值对。
2. 下面的部分显示当前存储的所有数据。

例如，输入KEY和VALUE，单击“设置”按钮，下方的表格就会出现对应的数据：

![021](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/web/021.png)

每行数据只有一个操作，就是从当前存储中删除。通过这个对话框，可以模拟SDK的少量KV存储的功能。

**注意：**由于是session的存储，关闭浏览器后对应的存储数据就会丢失。

## 通用UI接口

业务调用SDK的通用UI接口时，会以提示的形式展示：

![022](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/web/022.png)

## 用户

业务调用SDK获取用户信息的接口时，会触发授权流程（见上文），并返回固定的模拟数据。
