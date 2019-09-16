# 简介

虎牙小程序平台为PC（H5）小程序开发提供了独立的开发工具，该工具：

> - 完全独立于虎牙平台，不需要使用真实的用户运行虎牙直播PC客户端进行开播。
> - 提供完成的SDK功能，包括API接口和消息通道，返回的数据可以由开发者自行模拟。
> - 标题会显示当前构建的时间信息，目前的最新构建为：20190624113728

# 入门

下载虎牙小程序PC开发工具，地址如下：

| 版本 | | |
| - | - | - |
| 1.2.0 | [MAC](http://huyafile.msstatic.com/hy-ext-pc-devtool-mac-x64-1-2-0.zip) | [WIN](http://huyafile.msstatic.com/hy-ext-pc-devtool-win32-x64-1-2-0.zip) |
| 1.3.0 | [MAC](http://huyafile.msstatic.com/hy-ext-pc-devtool-mac-x64-1-3-0.zip) | [WIN](http://huyafile.msstatic.com/hy-ext-pc-devtool-win32-x64-1-3-0.zip) |

以PC为例，下载对应的开发工具，解压到任意目录，双击目录下面的`hy-ext-pc-devtool.exe`，打开虎牙小程序PC开发工具：

![001](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/pc/001.png)

开发环境分成三个部分：

* 左上角为小程序信息区域，包括小程序的Uuid、名称、图标、类型、路径和模拟token等。
* 右上角为宿主信息区域，包括当前直播间的主播昵称、订阅者信息、品类名称、人气、标题、直播时间、是否开播、周贡榜、粉丝榜、贵宾等信息，还有订阅、礼物和弹幕等功能按钮。
* 下方是日志输出区域，使用`hyExt.logger`接口打印的日志会显示在上面。

要在开发工具中显示小程序，首先需要在本地使用[开发工具](https://github.com/huya-ext/miniapp/wiki/%E8%84%9A%E6%89%8B%E6%9E%B6)创建一个小程序，执行`hyext run dev`，假设页面运行的地址是`http://localhost:8080`。

在小程序信息区域填入以下信息：

* 小程序Uuid为固定值，不能修改
* 小程序名称、小程序图标可以随意修改
* 选择小程序类型（目前只有一种）
* 小程序路径填入页面运行的地址，例如上述的`http://localhost:8080`
* 如果服务端有校验token，可以在小程序Token域中填入可以通过校验的token

这边用SDK提供的[demo页面](https://hyext.msstatic.com/hy-ext/1.2.0/dev/pc.html)继续演示。单击“加载”按钮，弹出一个面板：

![002](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/pc/002.png)

这样，虎牙小程序就可以运行在开发工具中了。

# 调试

虎牙小程序PC开发工具提供主播端完整的SDK功能，调用SDK的API时，涉及到直播间或者小程序后台的行为，有以下的处理方法：

* 涉及宿主信息（例如当前用户、主播、榜单数据等），在右上方的宿主区域输入。
* 涉及宿主能力（例如白板接口等），使用提示的方式表示调用宿主能力成功。
* 涉及宿主消息（例如礼物、弹幕等），提供UI进行消息的模拟。
* 涉及其他SDK功能（例如代理、存储等），提供本地模拟的方式实现。

## 宿主信息

右上方的宿主信息提供了几个关于当前宿主（直播间）信息的字段，包括：

* 主播昵称
* 订阅者信息
* 品类名称
* 人气
* 直播间标题
* 开播时间
* 是否开播
* 周贡榜
* 粉丝榜
* 贵宾

其中：

* 主播昵称、品类名称、人气、直播间标题、开播时间、是否开播直接修改即可。
* 订阅者
    * 输入订阅者的昵称，单击“增加”按钮，增加一个订阅者：![003](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/pc/003.png)
    * 单击“X”可以删除其中一个订阅者
* 周贡榜
    * 单击“周贡榜”按钮，弹出模拟周贡榜的弹框：![004](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/pc/004.png)
    * 在上方的表单区域输入用户昵称、用户头像和贡献值，单击“增加”按钮，增加一条周贡榜数据：![005](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/pc/005.png)
    * 单击数据上面的“删除”按钮可以删除掉该条数据
* 粉丝榜
    * 单击“粉丝榜”按钮，弹出模拟粉丝榜的弹框：![006](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/pc/006.png)
    * 在“粉丝标签名”中输入粉丝标签名
    * 在表单中填入用户昵称、用户头像、贡献值和粉丝等级，单击“增加”，增加一条粉丝榜数据：![007](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/pc/007.png)
    * 单击数据上面的“删除”按钮可以删除掉该条数据
* 贵宾
    * 单击“贵宾”按钮，弹出模拟贵宾的弹框：![008](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/pc/008.png)
    * 在上方的表单区域输入用户昵称、用户昵称、贵族等级和贵族名称，打你”增加“按钮，增加一条粉丝数据：![009](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/pc/009.png)
    * 单据数据上面的“删除”按钮可以删除掉该条数据

## 调用小程序后台接口

业务代码调用`hyExt.requestEbs()`方法会弹出模拟代理服务返回的对话框：

![010](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/pc/010.png)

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

![011](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/pc/011.png)

对于每个缓存的操作，有以下几种：

1. 第一个按钮是“应用到当前”，可以把缓存的内容重新填入第一个标签页的对应字段中。
2. 第二个按钮是“直接发送”，直接以缓存的内容作为SDK的返回，单击之后对话框也会自动关闭。
3. 第三个按钮是“删除”，从缓存中删除对应的内容。

宿主的消息、礼物、发言模拟都有类似的缓存功能，下面就不赘述了。

## 消息

消息的模拟通过左上方小程序信息区域的“消息”按钮提供。单击“消息”按钮，弹出模拟小程序消息的对话框：

![012](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/pc/012.png)

消息对话框的输入部分包括以下几个字段：

* 事件名：消息的事件名
* 事件内容：消息的内容

输入完毕后，单击“OK”按钮，对应小程序上的SDK会触发对应的小程序消息。

## 订阅

虎牙小程序PC开发工具可以模拟新用户订阅当前直播间的消息，单击右上方宿主信息的“订阅”按钮，弹出模拟新用户订阅的弹框：

![013](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/pc/013.png)

与宿主信息的订阅者区域类似，在输入框中输入订阅者的昵称，单击“增加”按钮，增加一个新的订阅用户：

![014](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/pc/014.png)

单击“X”按钮可以删除其中一个订阅者。输入完毕之后单击“OK”按钮，SDK会触发新用户订阅的消息。

## 礼物

虎牙小程序PC开发工具可以模拟直播间观众送礼的消息，单击右上方宿主信息的“礼物”按钮，弹出模拟观众送礼的弹框：

![015](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/pc/015.png)

模拟送礼的输入部分包括：

* 是否本人送礼：这个关系到宿主的本人送礼消息是否触发
* 送礼人的昵称
* 送礼人头像地址
* 礼物名称
* 礼物数量
* 礼物连击数

单击“OK”按钮，如果之前有监听过直播间的送礼情况（送礼信息符合过滤条件），SDK会收到对应的消息并传递给小程序的业务逻辑。

## 弹幕

虎牙小程序PC开发工具可以模拟直播间观众发送弹幕的消息，单击右上方宿主信息的“弹幕”按钮，弹出模拟观众发送弹幕的弹框：

![016](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/pc/016.png)

模拟发言的输入部分包括：

* 是否本人发言：这个关系到宿主的本人发言消息是否触发
* 发言人的昵称
* 发言人的头像地址
* 发言人的性别
* 发言人的贵族等级
* 发言人的粉丝等级
* 发言内容

单击“OK”按钮，如果之前有监听直播间的发言情况（发言信息符合过滤条件），SDK会收到对应的消息并传递给小程序的业务逻辑。

## 存储

开发工具以本地session存储形式提供了对应的接口进行模拟。点击左方小程序区的“存储”按钮，弹出模拟存储的对话框：

![017](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/pc/017.png)

对话框分成两部分：

* 上面的部分可以输入KEY和VALUE设置新的键值对。
* 下面的部分显示当前存储的所有数据。

例如，输入KEY和VALUE，单击“设置”按钮，下方的表格就会出现对应的数据：

![018](https://raw.githubusercontent.com/wiki/huya-ext/miniapp/images/dev/pc/018.png)

每行数据只有一个操作，就是从当前存储中删除。通过这个对话框，可以模拟SDK的少量KV存储的功能。

**注意：**由于是session的存储，关闭开发工具后对应的存储数据就会丢失。
