# 开放API 协议说明



#### 1.获取礼物素材列表

##### `GET https://open-apiext.huya.com/proxy/index?do=getLiveGiftInfoList`

##### 1.1.接口参数
| 参数名称           | 类型       | 描述                       |
| -------           | -------    | -------                  |
| appId             | string     | 开发者的appId             |            |
| iat             | int     | jwt签发时间（unix时间戳）             |
| exp             | int     | jwt过期时间（unix时间戳）           |
| sToken             | string     | jwt鉴权生成的token             |

##### 1.2.返回（JSON）

##### 返回字段

| 字段名称           | 类型       | 描述                       |
| -------           | -------    | -------                  |
| code             | int     | 参考下面的接口返回码             |
| message             | string     | 消息提示             |
| data[]["giftId"]             | int     | 礼物id             |
| data[]["giftCnName"]             | string     | 礼物英文名称           |
| data[]["giftEnName"]             | string     | 礼物中文名称             |
| data[]["iconUrl"]             | string     | 图标url             |
| data[]["gifUrl"]             | string     | gif url             |
| data[]["prizeYb"]             | double     | 礼物对应虎牙币价格，注：小于0表示该方式不可用             |
| data[]["prizeGoldbean"]             | int | 礼物对应金豆价格，注：小于0表示该方式不可用             |
| data[]["prizeSilverbean"]             | int| 礼物对应银豆价格，注：小于0表示该方式不可用             |

##### 接口返回码

| 返回码          | 描述                       |
| -------           | -------  |
| 200             | 成功     | 
| 407             | 鉴权失败     | 
| 500             | 查不到对应信息     | 
| 其他             | 失败     | 

##### 1.3.调用例子

```
curl "https://open-apiext.huya.com/proxy/index?do=getLiveGiftInfoList&appId=xxxxxxxxxx&iat=1556265172&exp=1556265800&sToken=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1NTg3MTM2MDAsImV4cCI6MTU1ODgwMDAwMCwicm9vbUlkIjo1MTg1MTIsImFwcElkIjoiZGV2OGM5ZTVhOTJkNmQzYSJ9.uG6l_MWKMyeX-pqi-925dIQsIIPGnSoBuYdXTnZmSqY"
```

##### 1.4.接口返回JSON

##### 成功返回
```
{
code: 200,
message: "成功",
data: [
 {
  prizeSilverbean: 1000,
  giftCnName: "虎粮",
  iconUrl: "https://huyaimg.msstatic.com/cdnimage/actprop/4_1__24_1551927228.jpg",
  gifUrl: "https://huyaimg.msstatic.com/cdnimage/actprop/4_1__gif_1532944034.gif",
  prizeYb: 0.1,
  giftId: 4,
  giftEnName: "huliang",
  prizeGoldbean: 100
 },
 {
  prizeSilverbean: -1,
  giftCnName: "藏宝图",
  iconUrl: "https://huyaimg.msstatic.com/cdnimage/actprop/12_1__24_1551927570.jpg",
  gifUrl: "https://huyaimg.msstatic.com/cdnimage/actprop/12_1__gif_1532944022.gif",
  prizeYb: 4999,
  giftId: 12,
  giftEnName: "bao",
  prizeGoldbean: 5000000
 }
]
}
```

##### 失败返回
```
{
  "code": 500,
  "message": "列表不存在",
  "data": null
}
```