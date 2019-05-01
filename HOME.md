# Getting Start
## 小程序创建流程
![](https://v-cms-img.huya.com/huya/hy-ext/new8.png)

## 开发者中心
。。。。
## 小程序商店
。。。。
## 终端



### 形态
一个完整的小程序需要需要对3个终端进行开发，亦可以根据实际需要，只对某个终端进行开发。

具体终端如下：
* 主播端: 用于主播在开播时设置小程序面向观众所展示的相关内容，入口放置于开播工具内。 
* 观众网页端: 在web端直播间内展示小程序内容，入口放置于视频下方的互动通道模块，点击即可打开。（更多放置入口目前正在开发中，敬请期待）。
* 观众APP端: 和观众网页端相似，区别在于在APP端直播间内展示小程序内容，入口放置于公屏右侧的互动通道模块，点击即可打开。（更多放置入口目前正在开发中，敬请期待）。

## 开发模式
* 小程序终端开发方式主要以Web前端开发的技术栈为主，包括 html+css+js 以及 React-Native
* 请务必使用官方提供的[脚手架(hyext)](https://github.com/huya-ext/miniapp/issues)进行开发，目前支持框架以及类库包括Vue、React、Jquery以及原生React-Native。
* 小程序会对开发者所使用的框架、插件依赖有所限制，如需新增插件与类库，可发送邮件至hy-ext@huya.com或到[github issue](https://github.com/huya-ext/miniapp/issues)反馈，我们会及时跟进。

主播端 | 观众网页端 | 观众APP端
------------ | ------------- | -------------
HTML + JS + CSS | HTML + JS + CSS | React-Native

[快速上手小程序开发](https://github.com/huya-ext/miniapp/wiki/%E5%89%8D%E7%AB%AF%E5%BC%80%E5%8F%91%E6%8C%87%E5%8D%97)

## 创建你的HelloWorld

1. 安装开发者工具脚手架
```
npm install npm install -g hyext
```
2. 初始化项目并选择框架
```
hyext init Hello World
```
![](https://v-cms-img.huya.com/huya/hy-ext/new9.png)

3. 执行命令启动本地服务开发
```
hyext run dev
```
![](https://v-cms-img.huya.com/huya/hy-ext/new10.png)

4. 开发完毕，执行命令生成zip包
```
hyext run build
```
5. 在开发者中心创建小程序并上传zip包，提交测试
6. 在小程序商店进行安装
7. 进入直播间，预览开发好的小程序。

## 如何开发小程序
* [Getting Start](https://github.com/huya-ext/miniapp/wiki/%E5%89%8D%E7%AB%AF%E5%BC%80%E5%8F%91%E6%8C%87%E5%8D%97)
* [开发者中心](http://iosdevtips.co/post/121756573323/ios-9-xcode-7-http-connect-server-error)
* [前端开发指南](http://iosdevtips.co/post/121756573323/ios-9-xcode-7-http-connect-server-error)
* [SDK & API使用](http://iosdevtips.co/post/121756573323/ios-9-xcode-7-http-connect-server-error)

