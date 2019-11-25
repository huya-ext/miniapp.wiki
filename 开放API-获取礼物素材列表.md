# 开放API 协议说明



#### 1.获取礼物素材列表

##### `GET https://open-apiext.huya.com/proxy/index?do=getLiveGiftInfoList`

##### 1.1.接口参数
| 参数名称           | 类型       | 描述                       |
| -------           | -------    | -------                  |
| appId             | string     | 开发者的appId             |            |
| iat             | int     | jwt签发时间（unix时间戳），即生成sToken的当前unix时间戳             |
| exp             | int     | jwt过期时间（unix时间戳），通常exp=iat+600，注意不少于当前时间且不超过当前时间60分钟 |
| sToken             | string     | jwt鉴权生成的token             |

##### 1.2.返回（JSON）

##### 返回字段

| 字段名称           | 类型       | 描述                       |
| -------           | -------    | -------                  |
| code             | int     | 参考下面的接口返回码             |
| message             | string     | 消息提示             |
| data[]["giftId"]             | int     | 礼物id             |
| data[]["giftCnName"]             | string     | 礼物中文名称           |
| data[]["giftEnName"]             | string     | 礼物英文名称             |
| data[]["iconUrl"]             | string     | 图标url             |
| data[]["gifUrl"]             | string     | gif url             |
| data[]["prizeYb"]             | double     | 礼物对应虎牙币价格，注：小于0表示该方式不可用             |
| data[]["prizeGoldbean"]             | int | 礼物对应金豆价格，注：小于0表示该方式不可用             |
| data[]["prizeSilverbean"]             | int| 礼物对应银豆价格，注：小于0表示该方式不可用             |
| data[]["giftInfoRoom"]                | string| json格式，生效直播间属性，表示该礼物所在直播间的特有属性，详见giftInfoRoom字段说明|
| data[]["giftInfoGame"]                | string| json格式，生效品类属性，表示该礼物所在品类的特有属性，详见giftInfoRoom字段说明 |

##### giftInfoRoom字段说明

| 字段名称           | 类型       | 描述                       |
| -------           | -------    | -------                  |
| roomId                 | int | 生效直播间的房间号       | 
| giftCnName             | string | 生效直播间的礼物名称，表示该礼物在本直播间的礼物名称       | 
| iconUrl               | string | 生效直播间的礼物图标url      | 
| gifUrl                 | string | 生效直播间的礼物gif url       | 

##### giftInfoGame字段说明

| 字段名称           | 类型       | 描述                       |
| -------           | -------    | -------                  |
gameId                | int | 生效品类的品类id       | 
gameGifUrl             | string | 生效品类的礼物名称，表示该礼物在本品类下的礼物名称       | 
gameIconUrl             | string | 生效品类的礼物图标url      | 
gameGiftCnName            | string | 生效品类的礼物gif url       | 

##### 接口返回码

| 返回码          | 描述                       |
| -------           | -------  |
| 200             | 成功     | 
| 407             | 鉴权失败     | 
| 500             | 列表不存在     | 
| 其他             | 失败     | 

##### 1.3.调用例子

```
curl "https://open-apiext.huya.com/proxy/index?do=getLiveGiftInfoList&appId=xxxxxxxxxxxx&iat=1556188391&exp=1556188991&sToken=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1NTYxODgzOTEsImV4cCI6MTU1NjE4ODk5MSwiYXBwSWQiOiJ4eHh4eHh4eHh4eHgifQ.DFdsMFu_VzPkUUS1eu_Kwyzvc6vSQ-x_HI3wEut72cU"
```

##### 1.4.接口返回JSON

##### 成功返回
```
{
code: 200,
message: "成功",
data: [
 {
  giftId: 4,
  giftCnName: "虎粮",
  giftEnName: "huliang",
  iconUrl: "https://huyaimg.msstatic.com/cdnimage/actprop/4_1__24_1551927228.jpg",
  gifUrl: "https://huyaimg.msstatic.com/cdnimage/actprop/4_1__gif_1532944034.gif",
  prizeYb: 0.1, 
  prizeSilverbean: 1000,
  prizeGoldbean: 100,
  giftInfoRoom: [
   {
    roomId: 660002,
    giftCnName: "稳住 能赢",
    conUrl: "https://huyaimg.msstatic.com/cdnimage/actprop/4_4__24_1553832476.jpg",
    gifUrl: "http://huyaimg.msstatic.com/cdnimage/actprop/4_4__gif_1511423631.gif",      
   },
   {
    roomId: 11423741,
    giftCnName: "稳住 能赢",
    gifUrl: "http://huyaimg.msstatic.com/cdnimage/actprop/4_4__gif_1511423631.gif",
    iconUrl: "https://huyaimg.msstatic.com/cdnimage/actprop/4_4__24_1553832476.jpg",   
   },
   ...
  ]
 },
 {
  giftId: 20206,
  giftCnName: "荧光棒",
  giftEnName: "glowstick",
  iconUrl: "https://huyaimg.msstatic.com/cdnimage/actprop/20206_1__24_1551927372.jpg",
  gifUrl: "https://huyaimg.msstatic.com/cdnimage/actprop/20206_1__gif_1550645314.gif",
  prizeYb: 0.1,
  prizeGoldbean: 100,
  prizeSilverbean: -1
  giftInfoGame: [
  {
   gameId: 2793,
   gameGiftCnName: "平底锅",
   gameGifUrl: "https://huyaimg.msstatic.com/cdnimage/actprop/20206_2__gif_1527652163.gif",
   gameIconUrl: "https://huyaimg.msstatic.com/cdnimage/actprop/20206_2__24_1554278820.jpg"
  },
  {
   gameId: 3307,
   gameGiftCnName: "空投箱",
   gameGifUrl: "https://huyaimg.msstatic.com/cdnimage/actprop/20206_4__gif_1527652196.gif",
   gameIconUrl: "http://huyaimg.msstatic.com/cdnimage/actprop/20206_4__24_1517557684.jpg",
  },
  ...
 ]
 }
 {
  giftId: 12,
  giftCnName: "藏宝图",
  giftEnName: "bao",
  iconUrl: "https://huyaimg.msstatic.com/cdnimage/actprop/12_1__24_1551927570.jpg",
  gifUrl: "https://huyaimg.msstatic.com/cdnimage/actprop/12_1__gif_1532944022.gif",
  prizeYb: 4999,
  prizeGoldbean: 5000000
  prizeSilverbean: -1,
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