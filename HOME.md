# 快速开始

## 小程序系统结构
![](https://v-cms-img.huya.com/huya/hy-ext/system.jpg)

小程序系统主要由以下部分构成：
* **小程开发平台**：
   * **开发核心**：
     * **小程序前端**：由宿主基础组件、开发SDK 以及开发者提交的小程序业务逻辑代码组成，可在虎牙直播间内运行
     * **小程序服务后台**：小程序平台提供的后台服务，包括小程序API，以及账号创建、小程序创建、上下架、代码构建、审核发布等
   * **开发者中心**：面向开发者的小程序管理后台，提供对小程序的配置、版本管理、审核发布等操作功能
* **小程序商店**：即虎牙小程序的应用商店，提供小程序搜索，以及主播添加/移除小程序功能
* **小程序**：即开发者开发的小程序，包括提交到虎牙开发者中心的小程序前端代码，以及对应的小程序后台（可选）

## 小程序创建流程
![](https://v-cms-img.huya.com/huya/hy-ext/new8.png)

## 开发者中心

提供简单易用的[小程序管理后台](https://ext.huya.com/)，方便开发者对小程序进行创建、设置、版本管理和发布等。[了解更多>>](https://github.com/huya-ext/miniapp/wiki/ems)

## 小程序商店

主播在[商店](https://appstore.huya.com/)能够对其直播间进行小程序的安装与卸载。

## 终端显示

### 形态
虎牙小程序支持在虎牙平台的主要终端运行小程序，开发者可根据具体业务场景设计对应终端的小程序。

具体终端如下：
* **主播端（PC端）**: 用于主播在PC主播端开播时设置小程序面向观众所展示的相关内容，入口放置于PC开播工具内。 

![](https://v-cms-img.huya.com/huya/hy-ext/pc1.jpg)
![](https://v-cms-img.huya.com/huya/hy-ext/pc2.jpg)

* **主播端（虎牙助手）**: 用于主播在虎牙助手APP开播时设置小程序面向观众所展示的相关内容，入口放置于虎牙助手APP工具内。 

![](https://v-cms-img.huya.com/huya/hy-ext/zhushou1.jpg)
![](https://v-cms-img.huya.com/huya/hy-ext/zhushou2.jpg)

* **观众网页端（WEB端）**: 在[虎牙主站](https://www.huya.com)直播间内展示小程序内容，入口放置于视频下方的互动通道模块，点击即可打开（更多放置入口目前正在开发中，敬请期待）。

![](https://v-cms-img.huya.com/huya/hy-ext/web1.jpg?123)


* **观众移动端（APP端）**: 和观众网页端相似，区别在于在APP端直播间内展示小程序内容，入口放置于公屏右侧的互动通道模块，点击即可打开（更多放置入口目前正在开发中，敬请期待）。
<center class="half">
    <img src="https://v-cms-img.huya.com/huya/hy-ext/app1.jpg" width="340"/>         <img src="https://v-cms-img.huya.com/huya/hy-ext/app2.jpg?123" width="340"/>
</center>

## 小程序开发

![dev](./images/hyext/dev.png)

虎牙小程序无论是在开发时还是正式发布后，终端的运行环境始终是线上环境，区别在于开发状态下的小程序终端的访问地址由本地开发服务所提供。

虎牙小程序具有多个终端，终端的开发技术栈目前有 Web 和 React-Native 两种，同时需要采用官方提供的[开发工具](https://github.com/huya-ext/miniapp/wiki/脚手架)进行开发。[了解更多>>](https://github.com/huya-ext/miniapp/wiki/脚手架#创建)

### 创建你的HelloWorld

#### 1. 安装开发者工具。

要求 node [8.x](https://nodejs.org/dist/latest-v8.x/) 或 [10.x](https://nodejs.org/dist/latest-v10.x/)，npm >= 5.2。

```
mkdir hello-world
cd hello-world
npm init -y
npm i -D hyext
```

#### 2. 创建项目。

```
npx hyext init
```

![hyext-init](./images/hyext/init.png)

这里选择 `vue` 或 `react`。

#### 3. 启动本地开发服务

```
npx hyext start
```

#### 4. 创建小程序

前往[开发者中心](https://ext.huya.com/)创建您的第一个程序。

![GitHub Logo](./images/ems/aa.png)

![GitHub Logo](./images/ems/cc.png)

#### 5. 创建小程序版本

点击小程序卡片，进入小程序版本管理页面，创建小程序的第一个版本。

![GitHub Logo](./images/ems/ff.png)

#### 6. 小程序设置

进入小程序设置页，按提示进行程序配置和访问权限设置。

![GitHub Logo](./images/ems/jj.png)

![GitHub Logo](./images/ems/asd.png)
![GitHub Logo](./images/ems/l.png)

#### 7. 安装

配置完毕后，点击![应用商店入口](./images/ems/gotoappstore.png)前往该小程序的应用商店详情页，使用一个拥有“主播身份”的账号点击“添加”以将该小程序安装到直播间。

![GitHub Logo](./images/appstore/add.png)

#### 8. 预览

主播安装完毕后，（白名单内的）观众在访问其直播间时，即会在互动通道栏查看到该小程序的入口，点击即可打开预览。（在此状态下的小程序的访问地址由本地开发服务所提供，需要本地开发服务已启动(`npx hyext start`)的情况下才能正常预览。）

![](https://v-cms-img.huya.com/huya/hy-ext/new19.png?v1)

#### 9. 更多

* [将内测版的小程序提交测试并分享他人体验](https://github.com/huya-ext/miniapp/wiki/ems#233-%E8%AE%BF%E9%97%AE%E6%9D%83%E9%99%90)
* [深入了解开发工具](https://github.com/huya-ext/miniapp/wiki/脚手架)
* [小程序API](https://github.com/huya-ext/miniapp/wiki/SDK文档)
* [开放API](https://github.com/huya-ext/miniapp/wiki/开放API接入说明)
* [小程序设计指南](https://github.com/huya-ext/miniapp/wiki/design)