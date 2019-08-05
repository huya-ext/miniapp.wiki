# App键盘遮挡问题解决

在虎牙小程序App端开发过程中，对于文本输入的一些组件经常会遇到手机上弹出的键盘挡住当前的视图的情况。因此需要使用 KeyboardAvoidingView 组件来解决这个常见问题，它能在弹出键盘的时候将视图整体上移，从而避免界面内容被键盘盖住。

## KeyboardAvoidingView简介

KeyboardAvoidingView是react-native自带的解决键盘遮挡问题的组件，主要包括以下属性：

- keyboardVerticalOffset：当rn页面离屏幕顶部还有一些距离（比如状态栏等等），利用此属性来补偿修正这段距离。

- behavior：包括height、padding和position三种。

- enabled：是否启用KeyboardAvoidingView，默认为true。

KeyboardAvoidingView的详细介绍和用例请参考 https://facebook.github.io/react-native/docs/keyboardavoidingview

## KeyboardAvoidingView用法

虎牙小程序中，KeyboardAvoidingView组件在Android 和 iOS 设备下表现不太一致，下面具体介绍下KeyboardAvoidingView用法。

### Android中KeyboardAvoidingView用法

Android使用KeyboardAvoidingView设置behavior为padding即可解决键盘遮挡问题。

### iOS中KeyboardAvoidingView用法
虎牙小程序模拟调试器中的rn页面顶部包括导航栏、模拟操作操作列表和模拟操作页面，iOS在使用KeyboardAvoidingView时需要设置keyboardVerticalOffset的值来修正这部分距离。

- 计算keyboardVerticalOffset的值

```
//获取屏幕高度
const {width, height} = Dimensions.get('window');

//获取rn页面高度
  _onLayout = (e) =>{
            NativeModules.UIManager.measure(e.target, (x, y, width, RNViewHeight, pageX, pageY) => {
                this.setState({height1 : height-RNViewHeight});       
            });
    }
```
 - 在KeyboardAvoidingView组件外面包一层view用来获取keyboardVerticalOffset值

```
      <View style={{ flex: 1, flexDirection: 'column',justifyContent: 'center',}} onLayout={(e)=>this._onLayout(e)}>
      <KeyboardAvoidingView style={{ flex: 1, flexDirection: 'column',justifyContent: 'center',}} behavior="padding" enabled   keyboardVerticalOffset={this.state.height1}>
       <ScrollView>
         ...
       </ScrollView>
      </KeyboardAvoidingView>     
      </View>
```