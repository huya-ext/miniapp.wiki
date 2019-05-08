#### EBS鉴权说明

> - 使用JWT算法
> - 请求API接口时需要从header中带过来
> - 鉴权token有时效性

###### 鉴权token样例

	eyJhbGciOiJIUzI1NiJ9.eyJjcmVhdG9yIjoiU1lTIiwicm9sZSI6IlUiLCJwcm9maWxlSWQiOiJ1bkltU09IbFFCc1kiLCJleHRJZCI6ImFhYWFhIiwiZXhwIjoxNTU1OTI4ODkxLCJ1c2VySWQiOiJ1bmVOaWFJbllYLzQxIiwiaWF0IjoxNTU1OTIxNjkxLCJyb29tSWQiOiIxMTM0IiwianRpIjoiMzg2MzAzMDgtNmM0OS00MjNiLWFlZTktYTM1NDg2ZTgwZDg0In0=.OABeHVDLpYqLNLEAx5yC3SGOuWyHvMJQUBlOGujvXRQ

###### 加密方式：

	signature = HMACSHA256(
	  base64UrlEncode(header) + "." +
	  base64UrlEncode(payload),	  
	  sercet	
	)

	JWT = base64UrlEncode(header) + "." +base64UrlEncode(payload) + "." + signature


###### payload样例

	{
		"creator": "SYS",
		"role": "U",
		"profileId": "unImSOHlQBsY",
		"extId": "aaaaa",
		"exp": 1555928891,
		"userId": "uneNiaInYX/41",
		"iat": 1555921691,
		"roomId": "1134",
		"jti": "38630308-6c49-423b-aee9-a35486e80d84"
	}


###### payload参数：

| 参数名称            | 类型   |  备注                                       |
| --------------- | ---- | -------------------- | 
| creator      | string  | 创建者（token生成方：SYS平台，DEV开发者）             |
| role      | string  | 用户身份：U用户，P主播（可选）              |
| profileId      | string  | 主播用户unionId              |
| extId      | string  | 小程序uuid              |
| exp      | number  | 过期时间戳（秒）              |
| userId      | string  | 用户unionId（可选）              |
| iat      | number  | token生成时间戳（秒）             |
| roomId      | string  | 主播房间号（可选）             |


