#### 主播单播接口

> - 接口权限需要审核，如有需求请联系咨询（hy-ext@huya.com）
> - 根据用户unionId下发主播端单播消息
> - 需要申请IP白名单
> - 频率限制（每分钟最高请求10次）

###### 接口调用说明

	http请求方式：POST
	https://apiext.huya.com/message/deliverByProfileId?appId=APPID&extId=EXTID


###### header参数：

| 参数名称            | 类型   |  备注                                       |
| --------------- | ---- | -------------------- | 
| authorization      | string  | 请求凭证（详细请查看[小程序API接入说明](https://github.com/huya-ext/miniapp/wiki/%E5%B0%8F%E7%A8%8B%E5%BA%8FAPI%E6%8E%A5%E5%85%A5%E8%AF%B4%E6%98%8E)）              |


###### POST参数（使用JSON方式提交）：

| 参数名称            | 类型   |  备注                                       |
| --------------- | ---- | -------------------- | 
| profileId      | string  | 主播唯一标识（unionId）              |
| event   | string  | 自定义事件标识 |
| message      | string  | 自定义消息内容（大小不超过5K）|


###### http正常返回参数说明：

| 参数名称            | 类型   |  备注                                       |
| --------------- | ---- | -------------------- | 
| status      | number  | 业务状态码              |
| msg   | string  | 响应描述 |



###### 业务状态码说明（status）：

| 参数名称            |  说明                                      |
| --------------- | -------------------- | 
| 0       | 成功              |
| 1001  | 参数错误 |
| 1002  | 调用失败 |
| 1003  | 服务器异常 |
| 1005  | 参数验证失败 |
| 1009  | 超出调用次数 |
| 1010  | 超出消息大小 |
