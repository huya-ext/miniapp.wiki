# 介绍               

虎牙小程序的开发需要使用脚手架hyext,安装和具体信息请查看[脚手架](https://github.com/huya-ext/miniapp/wiki/hyext)             
hyext支持react、vue、jquery、react-native四种框架开发，其中，react、vue、jquery用于虎牙小程序web版本的开发，react-native用于虎牙小程序app版本的开发

##web版本：以react为例         
通过hyext初始化项目选择react框架后，会生成一套如下图所示的react模板(其中内置了虎牙小程序sdk):

![](https://github.com/huya-ext/miniapp/wiki/images/react.png)

然后，运行如下命令启动一个本地server进行开发(访问[http://localhost:8080/](http://localhost:8080/)打开):         

```
	hyext run dev
```

现在，你将可以按照常规的react开发模式进行开发，无需做任何配置，且支持热更新。            

## app版本                       
通过hyext初始化项目选择react-native框架,并且输入你的开发者扩展id(appid)后，会生成一套如下图所示的react-native模板(其中内置了虎牙小程序sdk):

![](https://github.com/huya-ext/miniapp/wiki/images/react-native.png)

然后，运行如下命令启动一个本地server: 

```
	hyext run dev
```
       
同时在终端会生成一个开发二维码，现在，你将可以通过虎牙直播扩展测试app扫码展现你的应用，然后按照常规的react-native开发模式进行开发，无需做任何配置。
