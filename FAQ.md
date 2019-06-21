### 1.安装脚手架或者依赖很慢
考虑到网络环境，推荐使用淘宝的源 [cnpm](http://npm.taobao.org)，可以直接用下面的命令安装，然后在需要使用 npm 命令时改用 cnpm

```
npm install -g cnpm --registry=https://registry.npm.taobao.org
```

### 2.提示 project.config.json 找不到
脚手架创建完项目后，需要 `cd` 到项目根目录，然后执行 `hyext run dev`

### 3.如何成为开发者？
成功创建首个小程序，即自动成为开发者。

### 4.APP端的小程序支持web的开发方式吗？
目前暂不支持，后续会补充，敬请期待。

### 5.小程序能支持react,vue以外的框架吗？比如angular、backBone等。
对不起，目前暂不支持，后续会按需增加框架。

### 6.调试时，扫码识别无反应？
通过以下两点确保调试环境正常：
##### (1)建议通过电脑开WIFI，然后手机连接电脑的WIFI。
##### (2)手机和电脑必须在一个网下，如果在同一个网下扫码无效（AP隔离），参考(1)解决。
##### (3)如果是 Windows 平台，而且安装了 VMVare，请尝试在“控制面板-网络和 Internet-网络连接”中将 VMNet1 和 VMNet8 禁用。