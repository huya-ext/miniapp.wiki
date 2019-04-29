# 开始                   
hyext是虎牙小程序的前端开发脚手架，它提供了一套无需配置的现代构建设置。

## 安装             
hyext的安装非常简单，在终端执行如下命令即可！            

```
	npm install -g hyext
```

## 分类            
虎牙小程序分为web端和app端，并且app端目前只支持react-native，所以hyext也是一个可选框架的脚手架。                 
其中，web端可选的框架是react、vue、jquery，且它们除了框架不同，配置都一样；app端请选择react-native。

## 创建一个应用           

您需要在本地开发计算机上安装Node> = 8。 您可以使用nvm（macOS / Linux）或nvm-windows轻松地在不同项目之间切换Node版本。             

要创建新应用，您可以使用如下方式：                      

```
	hyext init myApp
```
           
这个命令将给出一个选项，你可以选择其中的某个框架作为应用的开发基础:                 

[](https://github.com/huya-ext/miniapp/wiki/images/hyext-init.png)

### web端选项               
开发web端应用需要选择react、vue或者jquery之一，运行上面的命令会在当前文件夹中创建一个名为myApp的目录。 在该目录中，它将生成初始项目结构并安装传递依赖项：

```
myApp
├── node_modules
├── index.html
├── project.config.js
└── src
    ├── assets
    ├── app.js
    ├── ...

```

其中，对于src目录，不同的框架会稍有不同。             

### app端              
app端使用react-native进行开发，运行上面的命令会在当前文件夹中创建一个名为myApp的目录。 在该目录中，它将生成初始项目结构并安装传递依赖项： 

```
myApp
├── node_modules
├── index.js
├── project.config.json
└── HelloWorld
    ├── App.js
    ├── ...

```

无论是web端还是app端的初始化，均没有配置或复杂的文件夹结构，只是构建应用程序所需的文件。 安装完成后，您可以打开项目文件夹：                 

```
	cd myApp
```
             
## 脚本命令                       
在新创建的项目中，您可以运行一些内置命令：                

### 一     

```
	hyext run dev
```

在开发模式下运行应用程序。 对于web端，打开http://localhost:8080以在浏览器中查看它；对于app端，将生成一个二维码，使用虎牙小程序开发者app扫码查看它.

                                    
### 二
```
	hyext run build
```

只对web端有效，产生打包后的代码到项目工程下的dist目录。                     

### 三

```
	hyext run release
```

生成上传源码目录。对于web端，将在项目工程下生成web目录;对于app端，将在项目工程下生成app目录。                                    
一个虎牙小程序由web端和app端构成，所以，当开发好该虎牙小程序时，需要通过该命令产生app目录和web目录源码包，然后将这两个目录打包成zip进行上传.                 

如：test.zip

[](https://github.com/huya-ext/miniapp/wiki/images/test-zip.png)

### 四  

```
	hyext run update
```

只对app端有效，用于更新虎牙小程序app SDK.