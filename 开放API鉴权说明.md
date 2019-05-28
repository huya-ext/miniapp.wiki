# 开放API 鉴权说明

虎牙开放API通过[JWT](https://jwt.io/)方式进行接入验签操作。

#### 1.JWT的结构：
JWT通过以下三部分组成：
```
    Header
    Payload
    Signature

    通过英文点号"."拼接成 Header.Payload.Signature
```
样例如下：
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1NTYxODgzOTEsImV4cCI6MTU1NjE4ODk5MSwiYXBwSWQiOiJ4eHh4eHh4eHh4eHgifQ.DFdsMFu_VzPkUUS1eu_Kwyzvc6vSQ-x_HI3wEut72cU
```

#### 2.各字段说明
##### 3.1 Header是一个JSON字符串，描述 JWT 的元数据：
```
{
    "alg": "HS256",
    "typ": "JWT"
}
```

- (1)alg属性表示签名的算法，字符串类型，默认是HS256（HMACSHA256）；
- (2)typ属性表示token的类型，字符串类型，统一为JWT；
- (3)将Header Json字符串进行base64UrlEncode（可在[jwt.io](https://jwt.io/)验证），转换后的字符串为：
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
```

##### 3.2 Payload
Payload 部分也是一个 JSON 对象，用来存放实际需要传递的数据。虎牙api约定以下字段：

	{
	   "iat":1556188391,
	   "exp":1556188991,
	   "appId":"xxxxxxxxxxxx"
	}

- (1)上面iat属性表示当前的unix时间戳，整型；
- (2)exp等于iat加600,即exp=iat+600，整型；
- (3)appId为开发者申请的开发者账号，字符串类型；
- (4)将上面的json string运用Base64URL算法（可以在jwt.io网站验证）；base64UrlEncode(Payload)，对应上面就是：
```
eyJpYXQiOjE1NTYxODgzOTEsImV4cCI6MTU1NjE4ODk5MSwiYXBwSWQiOiJ4eHh4eHh4eHh4eHgifQ
```
- *注意，JWT 默认是不加密的，任何人都可以读到，所以不要把秘密信息放在这个部分。

##### 3.3 Signature
Signature 部分是对前两部分的签名，防止数据篡改。
首先，需要指定一个密钥（secret），这个密钥对应的是开发者申请的appid的secret
- (1)使用HMACSHA256算法算出签名,完整的签名生成如下（可以在jwt.io官网验证）：

    HMACSHA256(
        base64UrlEncode(Header) + "." +
        base64UrlEncode(Payload),
        secret)

- (2)将算出的签名使用Base64URL算法转成字符串，对应的上面Header以及Payload（假设secret为123456）生成签名：
```
DFdsMFu_VzPkUUS1eu_Kwyzvc6vSQ-x_HI3wEut72cU
```
- (3)最后把 Header、Payload、Signature 三个部分拼成一个字符串，每个部分之间用"."（点）分隔，对应的就是上面完整的token：
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1NTYxODgzOTEsImV4cCI6MTU1NjE4ODk5MSwiYXBwSWQiOiJ4eHh4eHh4eHh4eHgifQ.DFdsMFu_VzPkUUS1eu_Kwyzvc6vSQ-x_HI3wEut72cU
```

#### 4.jwt官方网站上有各种语言的类库。


