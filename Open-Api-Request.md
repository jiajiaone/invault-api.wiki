# 协议规则
|||
|--|--|
|传输方式|为保证交易安全性，采用HTTPS传输  |
|提交方式|采用POST方法提交  |
|数据格式|提交和返回数据都为JSON格式  |
|字符编码|UTF-8字符编码  |
|签名算法|RSA，详情见签名算法  |

# 接口说明
对交易所 API申请服务说明，

为了保证安全性，因此请求参数会进行签名验证

所有请求操作均为统一请求地址和请求方式，

其中具体请求业务根据JSON-RPC规范参数中访问标识，method参数来区分。

## 请求地址

{env}:待定的域名地址

测试环境：{env}/open/api/v1

生产环境：{env}/open/api/v1

## 请求方式
POST

## 请求参数
**Header参数**
|参数名称|参数类型|是否必填|说明|
|--|--|--|--|
|timeStamp  |String  |是  |时间戳(毫秒) |
|keyStr  |String  |是  |密钥字符串（平台绑定返回 |
|sign  |String  |是  |签名（详情见签名算法） |

**Body参数**
|参数名称|参数类型|是否必填|说明|
|--|--|--|--|
|jsonrpc  |String  |Y  |指定JSON-RPC协议版本的字符串，必须准确写为“2.0” |
|method |String  |Y  |要调用方法名称的字符串， |
|id |String  |Y  |已建立客户端的唯一标识id，值必须包含一个字符串、数值或NULL空值。如果不包含该成员则被认定为是一个通知。该值一般不为NULL，若为数值则不应该包含小数。 |
|params |JSONObject  |N  |调用方法所需要的结构化参数值，该成员参数可以被省略。 |

## keyStr详情说明
keyStr为在应用平台中API管理中，将生成的公钥key绑定至对应钱包账号时

平台会产生API Key ID 用于接口请求时候keyStr

## 返回参数
|名称|类型|描述|
|--|--|--|
|jsonrpc |String  |指定JSON-RPC协议版本的字符串，必须准确写为“2.0  |
|method |String  |要调用方法名称的字符串  |
|id |String  |已建立客户端的唯一标识id，值必须包含一个字符串、数值或NULL空值。如果不包含该成员则被认定为是一个通知。该值一般不为NULL，若为数值则不应该包含小数。  |
|result |JSONObject |调用方法成功后返回的json  |
|error |JSONObject |调用方法失败后的提示信息  |

**成功示例**：
```
{
    "jsonrpc": "2.0",
    "method": "queryAllAddress",
    "result": {
        "name": "小明"
    },
    "id": 5136,
    "error": null
}
```

**失败示例**：
```
{
    "jsonrpc": "2.0",
    "method": "queryAllAddress",
    "result": null,
    "id": 2053,
    "error": {
        "code": "02012",
        "message": "币种参数不允许为空"
    }
}
```
## 请求示例

**示例图**：
![](https://uploader.shimo.im/f/rRKwwiQajpcYTKte.png!thumbnail?accessToken=eyJhbGciOiJIUzI1NiIsImtpZCI6ImRlZmF1bHQiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJhY2Nlc3NfcmVzb3VyY2UiLCJleHAiOjE2MzUzMjY5MTksImciOiJxWERwcERwcXZUQzlQWWdYIiwiaWF0IjoxNjM1MzI2NjE5LCJ1c2VySWQiOjcwNjg4NDI1fQ.vhvi12LTr9hRu1vBJFb8DenzYmLQQoe97raENe3LUsA)

body参数
```
{
    "id": 6191,
    "jsonrpc": "2.0",
    "method": "queryAssets",
    "params": {}
}
```

示例图:
![](https://uploader.shimo.im/f/J62o8XeLkwoiC603.png!thumbnail?accessToken=eyJhbGciOiJIUzI1NiIsImtpZCI6ImRlZmF1bHQiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJhY2Nlc3NfcmVzb3VyY2UiLCJleHAiOjE2MzUzMjY5MTksImciOiJxWERwcERwcXZUQzlQWWdYIiwiaWF0IjoxNjM1MzI2NjE5LCJ1c2VySWQiOjcwNjg4NDI1fQ.vhvi12LTr9hRu1vBJFb8DenzYmLQQoe97raENe3LUsA)





|名称|类型|描述|
|--|--|--|
|externalOrderId  |String  |托管平台交易唯一ID  |