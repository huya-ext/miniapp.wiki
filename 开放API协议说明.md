# 开放API 协议说明

### 一、协议说明

#### 1.command命令请求json格式
```
{
    "command":"subscribeNotice",
    "data":["getMessageNotice","getVipEnterBannerNotice","getSendItemNotice", "getOnTVAwardNotice", "getOpenNobleNotice", "getOpenGuardianNotice"],
    "reqId":"请求端的某一次请求的唯一标识",
}
```
##### 1.1目前支持两种命令：

- (1)subscribeNotice: 订阅消息命令；
- (2)unsubscribeNotice: 取消订阅消息命令；
- (3)各个字段介绍：
    - command：即上面的两种命令中的一种；
    - data：命令的参数，目前支持以下几种消息
         - getMessageNotice: 弹幕消息
         - getVipEnterBannerNotice: 高级用户进场消息
         - getSendItemNotice: 送礼消息
         - getOnTVAwardNotice: 上电视中奖
         - getOpenNobleNotice: 开通续费贵族 
         - getOpenGuardianNotice: 开通续费守护
         - getUserMutedNotice: 房管禁言
         - getShareLiveNotice: 分享直播间
         - getCaptionsNotice: 直播间语音识别字幕
    - reqId：在发送命令是客户端生成的唯一id，只是用于对应命令与命令对应的rsp；
- (4)可以在同一个websocket连接中通过发送命令，来同时订阅多个事件，也可以取消订阅，更加灵活


#### 2.通用回包结构，包括命令回包（订阅/取消订阅），以及所有的订阅通知消息通用返回json数据格式
```
{
    "notice:"xxxxxxxxx";         //对应通知类型，command：表示命令回包；getMessageNotice：弹幕事件；getSendItemNotice：送礼事件；getVipEnterBannerNotice：进场事件
    "data":{},                   //data对应的数据根据notice来解析，不同的notice对应不同的结构
    "statusCode":xxx,            //返回码，成功200
    "statusMsg":"xxxxxxx"        //其他错误返回的描述信息
}
```
#### 3.命令回包对应data字段，对应notice：command
```
{
    "command":"subscribeNotice",           //对应的命令（订阅/取消订阅），subscribeNotice：订阅； unsubscribeNotice：取消订阅
    "data":["getMessageNotice","getVipEnterBannerNotice"，"getSendItemNotice"],  //command执行操作的对应的开放平台开放的接口数组
    "failedList":[""],  		   //当ret等于1 部分失败时对应data中的失败列表
    "reqId":"请求端的某一次请求的唯一标识",  //客户端command请求的唯一标识，客户端生成的，服务器回填，用于标识某一次comman请求与对应的请求rsp
    "ret":xxx,  			  //错误码，命令执行的返回码，全部成功为0，部分成功为1，全部失败为-1；
    "msg":"xxxxx"   		          //对应ret的msg信息 
}
```
#### 4.弹幕事件对应通用回包结构data字段，对应notice：getMessageNotice
```
{
    "badgeName":"小九",                //粉丝徽章名称
    "content":"我靠",                 //弹幕内容
    "fansLevel":7,                    //粉丝等级
    "nobleLevel":4,                   //贵族等级
    "unionId":"xxxxxx",               //unionId为用户唯一的加密字符串Id
    "roomId":10004859,                //房间号
    "sendNick":"我是一颗小虎牙",       //发送弹幕的用户昵称
    "senderAvatarUrl":"",             //发送弹幕的用户头像
    "senderGender":1,                //发送弹幕的用户性别
    "senderLevel":10,                //用户等级
    "showMode":0
}
```
#### 5.送礼事件对应通用回包结构data字段，对应notice：getSendItemNotice
```
{
    "badgeName":"小九",                 //粉丝徽章名称
    "fansLevel":5,                      //粉丝徽章等级
    "itemId":20206,                     //礼物id
    "itemName":"荧光棒",                 //礼物名称
    "nobleLevel":2,                     //贵族等级
    "presenterNick":"009一个字啊",       //主播昵称
    "roomId":10004859,                  //房间号
    "sendItemComboHits":4,              //送礼连击数
    "sendItemCount":1,                  //送礼数量
    "sendNick":"我是一颗小虎牙",         //送礼用户昵称
    "senderAvatarurl":"http://huyaimg.msstatic.com/avatar/1025/06/fc11540e8d823369d21988b7b52996_180_135.jpg"，
    "senderLevel":10,                   //用户等级
    "totalPay":10,                      //此次送礼支付总额（单位：分）
    "unionId":"xxxxxx"                  //送礼用户唯一加密字符串id
}
```
#### 6.高级用户进场事件对应通用回包结构data字段，对应notice：getVipEnterBannerNotice
```
{
    "badgeName":"小九",       //粉丝徽章名称
    "fansLevel":5,            //粉丝等级
    "nobleLevel":6,          //贵族等级
    "nobleName":"帝皇",       //贵族名称
    "unionId":"xxxxxx",      //进场用户唯一加密字符串id
    "roomId":10004859,       //房间号
    "userAvatarUrl":"http://test.huyaimg.msstatic.com/avatar/1060/b5/f3cccacf0a4efdcb0dacfaf6ed32b3_180_135.jpg?1510058616",
    "userNick":"仙剑其夏装",  //进场用户昵称
    "userLevel":10           //进场用户等级
}
```
#### 7.上电视中奖事件，对应notice：getOnTVAwardNotice
```
{
    "roomId":1234567,           //房间号
    "title":"上电视主题",        //房间主播设置的上电视主播
    "awardName":"奖品名称",      //房间主播设置的奖品名称
    "awardNum":1,               //房间主播设置的上电视最大中奖数量
    "endTime":1545466778,       //结束时间
    "awardUserList":[{"unionId":"xxxxxxxxxx", "userNick":"xxxxxx", "userLevel":10, "awardName":"xxxxx", "content":"xxxxx", }]   //中奖列表
}
```
#### 8.开通续费贵族事件，对应notice：getOpenNobleNotice
```
{
    "startTime":1561910400,         //贵族生效unix时间戳
    "endTime":1569686399,           //贵族失效unix时间戳
    "openFlag":1,                   //1代表首次(非贵族开通任一贵族,或者低等级贵族更换高等级的贵族操作,都并入到首开)，2代表续费
    "months":1,                     //开通月数
    "nobleLevel":6,                 //贵族等级
    "nobleName":"帝皇",             //贵族名称
    "presenterNick":"‘九九\"啊哈哈", //主播昵称
    "roomId":10004859,
    "unionId":"unKbNwiZUXelTGihqCaRum3ky5QbomoGog",  //用户唯一加密字符串id
    "userAvatarUrl":"",             //用户头像
    "userLevel":14,                 //用户等级
    "userNick":"xxxxxxxx"           //用户昵称
}
```
#### 9.开通续费守护事件，对应notice：getOpenGuardianNotice
```
{
    "startTime":1561910400,         //守护生效unix时间戳
    "endTime":1569686399,           //守护失效unix时间戳
    "openDays":60,                  //开通或者续费天数
    "lastGuardianLevel":1,          //开通或者续费之前的守护等级
    "openGuardianLevel":3,          //开通或续费后守护等级
    "presenterNick":"‘九九\"啊哈哈", //主播昵称
    "roomId":10004859,
    "unionId":"unKbNwiZUXelTGihqCaRum3ky5QbomoGog",  //用户唯一加密字符串id
    "userAvatarUrl":"",             //用户头像
    "userLevel":14,                 //用户等级
    "userNick":"xxxxxxxx"           //用户昵称
}
```
#### 10.房管禁言事件，对应notice：getUserMutedNotice
```
{
    "auditorNick":"xxxxxxxxx",                                //房管昵称
    "auditorRole":2,                                          //房管身份标识，1超管，2普通房管或公会管理
    "auditorUnionId":"unJPqBTOU3FEM/Ti3ckv6zB4EjTmbJE2Ij",    //房管unionId
    "mutedTime":604800,                                       //封禁时长，单位秒s
    "autoUnmutedTime":1563528843,                             //自动解禁时间，unix时间戳
    "mutedAction":0,                                          //封禁操作(0-禁言，1-封入黑名单)
    "mutedReasonType":0,                                      //理由类型(0-默认理由，1-恶意刷屏，2-谩骂，3-刷广告，4-其他理由)
    "mutedReasonDetail":"",                                   //理由详情（有可能为空）
    "mutedUserNick":"xxxxxxxx",                               //被封禁用户昵称
    "mutedUserText":"xxxxxxxxxxxxxxxxx",                      //公屏区的封禁内容，或者表示封禁入口途径（比如从榜单封禁）
    "mutedUserUnionId":"und91n4GT9DHuG/IkTIJV7gV7S2IB3C5Q8",  //被封禁用户的unionId
    "roomId":12214
}
```
#### 11.分享直播间事件，对应notice：getShareLiveNotice
```
{
    "actionUrl":"xxxxxxxxxxxxxx",                  //直播间跳转链接
    "content":"",                                  //分享内容
    "imageUrl":"",                                 //分享图片的url
    "presenterUnionId":"xxxxxxxxxxxxxxx",          //主播唯一加密字符串id
    "roomId":16780937,                             //房间号
    "shareType":0,                                 //分享类型，默认0
    "sharerNick":"会飞的小小菠萝呀",                 //分享直播间用户昵称
    "sharerUnionId":"xxxxxxxxxxxxxxxx",            //分享直播间用户唯一加密字符串id
    "subtitle":"",                                                       //直播间副标题
    "title":"房间号16780937 -【星秀】大家好~欢迎大家来到小天儿的直播间"     //直播间标题
}
```
#### 12.直播间语音识别字幕，对应notice：getCaptionsNotice
```
{
    "roomId":12345,                         //房间号
    "pts":321434,                           //音频pts
    "duration":10,                          //音频流持续时间，单位：s
    "text":"xxxxxx",                        //语音识别出的文本内容
}
```
### 二、返回json数据例子：

#### 1.发送命令的rsp：
```
{
    "data":
    {
        "command":"subscribeNotice",
        "data":["getMessageNotice","getVipEnterBannerNotice","getSendItemNotice"],
        "failedList":[""],
        "msg":"sucess",
        "reqId":"123456789",
        "ret":0
    },
    "notice":"command",
    "statusCode":200,
    "statusMsg":""
}
```
#### 2.高级用户进场消息
```
{
    "data":
    {
        "nobleLevel":4,
        "nobleName":"公爵",
        "roomId":10007263,
        "unionId":"opQ0/FU7vxxRFnbSNoIaCyBXjKhkZ70mYy",
        "userAvatarUrl":"",
        "userNick":"xxxxxxx",
        "userLevel":10
    },
    "notice":"getVipEnterBannerNotice",
    "statusCode":200,
    "statusMsg":""
}
```
#### 3.弹幕消息
```
{
    "data":
    {
        "badgeName":"小九",
        "content":"哈哈哈哈哈哈",
        "fansLevel":9,
        "nobleLevel":4,
        "roomId":10007263,
        "sendNick":"xxxxxxx",
        "senderAvatarUrl":"",
        "senderGender":1,
        "senderLevel":10,
        "showMode":0,
        "unionId":"opQ0/FU7vxxRFnbSNoIaCyBXjKhkZ70mYy"
    },
    "notice":"getMessageNotice",
    "statusCode":200,
    "statusMsg":""
}
```
#### 4.送礼消息
```
{
    "data":
    {
        "fansLevel":3,
        "badgeName":"小九",
        "nobleLevel":2,
        "itemName":"血瓶",
        "presenterNick":"xxxxxxx",
        "roomId":10007263,
        "sendItemComboHits":1,
        "sendItemCount":1,
        "sendNick":"xxxxxxx",
        "senderAvatarurl":"",
        "senderLevel":10,
        "unionId":"opQ0/FU7vxxRFnbSNoIaCyBXjKhkZ70mYy"
    },
    "notice":"getSendItemNotice",
    "statusCode":200,
    "statusMsg":""
}
```
#### 5.上电视中奖消息
```
{
    "data":
    {
        "awardName":"1111",
        "awardNum":2,
        "awardUserList":[{"awardName":"1111","content":"看我独占电视","unionId":"unAa+8o5UV3yIM/I1fqsH2/SfgyIs0YLQS","userNick":"虎牙直播-xxxxx", "userLevel":10}],
        "endTime":1556260699,
        "roomId":10006965,
        "title":""
    },
    "notice":"getOnTVAwardNotice",
    "statusCode":200,
    "statusMsg":""
}
```