# 开放API 协议说明



#### 1.根据房间号获取签约公会信息

##### `GET https://open-apiext.huya.com/channel/index?do=getChannelInfoByRoom`

##### 1.1.接口参数
| 参数名称           | 类型       | 描述                       |
| -------           | -------    | -------                  |
| appId             | string     | 开发者的appId             |
| roomId             | int     | 房间号             |
| iat             | int     | jwt签发时间（unix时间戳）             |
| exp             | int     | jwt过期时间（unix时间戳）           |
| sToken             | string     | jwt鉴权生成的token             |

##### 1.2.调用例子

```
curl "https://open-apiext.huya.com/channel/index?do=getChannelInfoByRoom&roomId=334224&appId=dev235kljsf234lkfsdfdf&iat=1556265172&&exp=1556265800&sToken=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1NTg3MTM2MDAsImV4cCI6MTU1ODgwMDAwMCwicm9vbUlkIjo1MTg1MTIsImFwcElkIjoiZGV2OGM5ZTVhOTJkNmQzYSJ9.uG6l_MWKMyeX-pqi-925dIQsIIPGnSoBuYdXTnZmSqY"
```

##### 1.3.接口返回JSON

##### 成功返回
```
{
  "code": 200,//200:成功，407:鉴权失败，500:查不到对应信息，其他：失败
  "message": "",//消息提示
  "data": {
    "channelDesc": "虎牙官方星秀公会",//公会描述
    "isPlaintum": true,//true:白金公会;false:非白金公会
    "channelName": "虎牙星秀",//公会名称
    "channelNumber": 9068,//公会号
    "channelLogo": "https://huyaimg.msstatic.com/cdnimage/channellogo/5f18/72/9209e0c0f851a53a7b04d5b359_100_100_1534313187040.jpg"//公会LOGO
  }
}
```

##### 失败返回
```
{
  "code": 500,//200:成功，407:鉴权失败，500:查不到对应信息，其他：失败
  "message": "房间号不存在",//消息提示
  "data": null
}
```