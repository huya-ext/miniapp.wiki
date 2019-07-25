# 开始    

`hyext`是虎牙小程序的前端开发命令行工具，用于执行项目创建、初始化、打包服务等任务。

## 安装 

依赖 node >= 8.2.0 

```
npm install -g hyext
```

> 如果执行 hyext 遇到报错`env: node\r: No such file or directory`，可以如下解决：

```
which hyext //显示 hyext.js 所在位置
vim 上面输出的位置
输入 :set ff=unix，回车
输入 :wq，回车
```

## 开发            

虎牙小程序分为 Web端 和 App端，并且App端目前只支持采用 React-Native 开发。 

此外，`hyext` 为Web端开发提供了几个与主流前端框架（React/Vue/jQuery）相对应的开发模板。

### 创建项目

```
hyext init myApp
```
根据需要开发的终端类型和个人技术喜好选择开发模板：

![](https://github.com/huya-ext/miniapp/wiki/images/hyext-init.png)

该命令会生成初始项目结构并安装传递依赖项，例如：

```
myApp
├── node_modules
├── index.html
├── streamer.html
├── project.config.js
└── src
    ├── assets
    ├── app.js
    ├── ...

```

脚手架对每种框架内置了常用库的支持，暂不支持引用平台允许的任何其它的第三方类库，内置的库可直接通过`import`引用，如:             

```
import React from 'react';
import ReactDOM from 'react-dom';
```

### react模板内置常用库     

[react@16.8.3](https://github.com/facebook/react)  
[react-dom@16.8.3](https://www.npmjs.com/package/react-dom)  
[redux@4.0.1](https://github.com/reduxjs/redux)  
[react-redux@6.0.1](https://github.com/reduxjs/react-redux)  
[redux-logger@3.0.6](https://github.com/LogRocket/redux-logger)  
[redux-thunk@2.3.0](https://github.com/reduxjs/redux-thunk)  
[react-swipe@6.0.4](https://github.com/voronianski/react-swipe)  
[react-router@5.0.1](https://github.com/ReactTraining/react-router)  
[react-router-dom@5.0.1](https://github.com/ReactTraining/react-router)  
[prop-types@15.7.2](https://github.com/facebook/prop-types)  
[classnames@2.2.6](https://github.com/JedWatson/classnames)  
[mobx@3.0.0](https://github.com/mobxjs/mobx)  
[mobx-react@4.1.0](https://github.com/mobxjs/mobx-react)  
[antd@3.16.3](http://ant.design/index-cn)  
[antd-mobile@2.2.11](https://mobile.ant.design/index-cn)  

### vue模板内置常用库             

[vue@2.6.10](https://github.com/vuejs/vue)  
[vuex@3.1.0](https://github.com/vuejs/vuex)  
[vue-router@3.0.5](https://github.com/vuejs/vue-router)  
[ant-design-vue@1.3.8](https://vue.ant.design/docs/vue/introduce/)  
[vue-awesome-swiper@3.1.3](https://github.com/surmon-china/vue-awesome-swiper)  

### jquery模板内置常用库   
          
[jquery@3.4.0](https://github.com/jquery/jquery)  
[lodash@2.0.0](https://github.com/lodash/lodash)  
[swiper4.5.0](https://github.com/nolimits4web/swiper)  

### web端SDK引用

对于主播端，请在html中引用如下sdk链接:           
```
https://hyext.msstatic.com/hy-ext/1.1.0/hy-ext-pc.js
```
对于用户端，请在html中引用如下sdk链接:           
```
https://hyext.msstatic.com/hy-ext/1.1.0/hy-ext-web.js
```

### app端    

app端使用react-native进行开发，运行上面的命令会在当前文件夹中创建一个名为myApp的目录。 在该目录中，它将生成初始项目结构并安装传递依赖项： 

```
myApp
├── node_modules
├── index.js               //用户端入口文件
├── index_streamer.js      //主播端入口文件
├── project.config.json
└── HelloWorld             //用户端源码目录
    ├── App.js
    ├── ...
└── HelloWorldStreamer     //主播端源码目录
    ├── App.js
    ├── ...

```

无论是web端还是app端的初始化，均没有配置或复杂的文件夹结构，只是构建应用程序所需的文件。 安装完成后，您可以打开项目文件夹：                 

```
cd myApp
```
             
## 脚本命令    

在新创建的项目中，您可以运行一些内置命令：                

### 一 开发模式    

```
hyext run dev
```

在开发模式下运行应用程序。 

对于web端，打开 http://localhost:8080 以在浏览器中查看它：

WEB示例:
![](https://v-cms-img.huya.com/huya/hy-ext/new17.png)

对于app端，将生成一个二维码，使用虎牙小程序开发者app扫码查看它。app 端额外支持参数 `streamer`，即 `hyext run dev streamer`，用于调试主播端的小程序，同时需要使用主播端的客户端进行扫码调试。

APP示例:
![](https://v-cms-img.huya.com/huya/hy-ext/new16.png)
                             
### 二 生产模式

```
hyext run build
```

只对web端有效，产生打包后的代码到项目工程下的dist目录。                     

### 三 打包上传模式

```
hyext release
```

生成上传源码目录。对于web端，将在项目工程下生成web目录;对于app端，将在项目工程下生成app目录。                                    
一个虎牙小程序由web端和app端构成，所以，当开发好该虎牙小程序时，需要通过该命令产生app目录和web目录源码包，然后将这两个目录打包成zip进行上传.                 

如：test.zip

![](https://github.com/huya-ext/miniapp/wiki/images/test-zip.png)

### 四 更新SDK

只对app端有效，用于更新虎牙小程序app SDK.

```
//更新用户端 SDK
hyext update

//更新主播端 SDK
hyext update streamer
```


### 五 安装依赖

官方默认只支持上面列出的各个框架的内置常用库，如果需要额外的依赖用于开发，请发邮件到hy-ext@huya.com进行申请，待通过后，需要先更新脚手架:                     

```
npm update -g hyext
```
然后，使用如下命令安装你的依赖:  
   
```
hyext install <dependency>
``` 
                
如果dependency为空，则将安装当前所选框架需要的所有依赖。另外，app 端支持参数 `streamer`，即 `hyext install <dependency> streamer`，用于安装主播端 ReactNative SDK 的特定版本。

### 六 添加主播端入口 (hyext version >= 1.0.26)

只对 app 端有效。使用 <=1.0.25 版本的的 hyext 创建的项目默认只包含用户端的入口文件，即 index.js，如果需要同时开发主播端小程序，则可以升级 hyext，并执行 `hyext addstreamer` 来添加主播端入口文件 index_streamer.js 及相关依赖。

使用 hyext >= 1.0.26 版本创建的项目默认包含两端的入口文件，无需执行此命令。