# 开放API 鉴权说明

虎牙开放API通过[JWT](https://jwt.io/)方式进行接入验签操作。

### 1.JWT的结构：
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

### 2.各字段说明
#### 3.1 Header
Header部分是一个JSON字符串，描述 JWT 的元数据：
```
{
    "alg": "HS256",
    "typ": "JWT"
}
```

- 1.alg属性表示签名的算法，字符串类型，默认是HS256（HMACSHA256）；
- 2.typ属性表示token的类型，字符串类型，统一为JWT；
- 3.将Header对应的Json字符串进行base64UrlEncode(header)（可在[jwt.io](https://jwt.io/)验证），转换后的字符串为：
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
```

#### 3.2 Payload
Payload部分也是一个JSON字符串，用来存放实际需要传递的数据。
以下是虎牙开放API约定的必填字段：
```
{
    "iat":1556188391,
    "exp":1556188991,
    "appId":"xxxxxxxxxxxx"
}
```
- 1.iat属性表示当前时间的unix时间戳，整型；
- 2.exp属性表示过期时间的unix时间戳，整型，通常设置10分钟有效，即exp=iat+600；
- 3.appId属性为开发者申请的开发者账号，字符串类型；
- 4.将Payload对应的Json字符串进行base64UrlEncode(payload)（可在[jwt.io](https://jwt.io/)验证），转换后的字符串为：
```
eyJpYXQiOjE1NTYxODgzOTEsImV4cCI6MTU1NjE4ODk5MSwiYXBwSWQiOiJ4eHh4eHh4eHh4eHgifQ
```
- *注意，JWT的数据传递默认是不加密的，请不要把秘密信息放在这个部分。*

#### 3.3 Signature
Signature部分是对前两部分（Header和Payload）的签名，防止数据篡改。

- 1.首先需要指定一个密钥（secret），这个密钥对应的是开发者申请的appId的secret。
- 2.使用HMACSHA256算法计算出签名,完整的签名生成如下（可在[jwt.io](https://jwt.io/)验证）（例子中的secret为123456）：
```
HMACSHA256(
    base64UrlEncode(Header) + "." +
    base64UrlEncode(Payload),
    secret)    //**注意：secret不需要base64UrlEncode**
```
- 3.将计算出的签名进行base64UrlEncode（可在[jwt.io](https://jwt.io/)验证），转换后的字符串为：
```
DFdsMFu_VzPkUUS1eu_Kwyzvc6vSQ-x_HI3wEut72cU
```
#### 3.4 JWT串(sToken)

最后把Header、Payload、Signature三个部分拼成一个字符串，每个部分之间用"."（点）分隔，上面例子对应的JWT串(sToken)是：
```
拼成：Header.Payload.Signature

eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1NTYxODgzOTEsImV4cCI6MTU1NjE4ODk5MSwiYXBwSWQiOiJ4eHh4eHh4eHh4eHgifQ.DFdsMFu_VzPkUUS1eu_Kwyzvc6vSQ-x_HI3wEut72cU
```

### 3.jwt官方网站上有各种语言的类库。


