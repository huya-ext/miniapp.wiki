# 开放API 鉴权说明

> JWT Token，虎牙api接入验签说明、使用介绍（jwt相关详细可以参考官方网站：https://jwt.io/）

### 一、JWT 的数据结构

#### 1.实际的 JWT 大概就像下面这样，它是一个很长的字符串，中间用点（.）分隔成三个部分。
注意，JWT 内部是没有换行的。
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1NTYxODgzOTEsImV4cCI6MTU1NjE4ODk5MSwicm9vbUlkIjoxMDAwNzI2MywiYXBwSWQiOiJ4eHh4eHh4eHh4eHgifQ.b_SzsgUdAycx0IMNdDGvKXj5wFZhotNWA8i7-wxP7sg
```

#### 2.JWT 的三个部分依次如下。
```
    Header（头部） 
    Payload（负载） 
    Signature（签名） 
```
写成一行，就是下面的样子:
Header.Payload.Signature

#### 3.各字段说明（不用关心head与payload json中key的字典序，按照自己代码生成完成token）
##### 3.1 Header 部分是一个 JSON 对象，描述 JWT 的元数据，通常是下面的样子。

	{
	    "alg": "HS256",
	    "typ": "JWT"
	}

- (1)上面alg属性表示签名的算法（algorithm），字符串类型，默认是 HMAC SHA256（写成 HS256）；
- (2)typ属性表示这个令牌（token）的类型（type），字符串类型，JWT 令牌统一写为JWT；
- (3)接入虎牙api也是使用HMAC SHA256加密算法，将json string运用Base64URL算法(可在jwt.io网站验证)，base64UrlEncode(Header)对应转换后字符串为eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9

##### 3.2 Payload
Payload 部分也是一个 JSON 对象，用来存放实际需要传递的数据。虎牙api约定以下字段：

	{
	   "iat":1556188391,
	   "exp":1556188991,
	   "roomId":10007263, 
	   "appId":"xxxxxxxxxxxx"
	}

- (1)上面iat属性表示当前的unix时间戳，整型；
- (2)exp等于iat加600,即exp=iat+600，整型；
- (3)roomId为房间号，整型；
- (4)appId为开发者申请的开发者账号，字符串类型；
- (5)将上面的json string运用Base64URL算法（可以在jwt.io网站验证）；base64UrlEncode(Payload)，对应上面就是：
-    eyJpYXQiOjE1NTYxODgzOTEsImV4cCI6MTU1NjE4ODk5MSwicm9vbUlkIjoxMDAwNzI2MywiYXBwSWQiOiJ4eHh4eHh4eHh4eHgifQ
- *注意，JWT 默认是不加密的，任何人都可以读到，所以不要把秘密信息放在这个部分。

##### 3.3 Signature
Signature 部分是对前两部分的签名，防止数据篡改。
首先，需要指定一个密钥（secret），这个密钥对应的是开发者申请的appid的secret
- (1)使用HMACSHA256算法算出签名,完整的签名生成如下（可以在jwt.io官网验证）：

    HMACSHA256(
        base64UrlEncode(Header) + "." +
        base64UrlEncode(Payload),
        secret)

- (2)将算出的签名使用Base64URL算法转成字符串，对应的上面Header以及Payload（假设secret为123456）生成签名：b_SzsgUdAycx0IMNdDGvKXj5wFZhotNWA8i7-wxP7sg
- (3)最后把 Header、Payload、Signature 三个部分拼成一个字符串，每个部分之间用"."（点）分隔，对应的就是上面完整的token：
    		eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1NTYxODgzOTEsImV4cCI6MTU1NjE4ODk5MSwicm9vbUlkIjoxMDAwNzI2MywiYXBwSWQiOiJ4eHh4eHh4eHh4eHgifQ.b_SzsgUdAycx0IMNdDGvKXj5wFZhotNWA8i7-wxP7sg

#### 4.jwt官方网站上有各种语言的类库。


