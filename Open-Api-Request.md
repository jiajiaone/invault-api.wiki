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


# 接口详情说明
## 资产&地址
### 查询钱包下资产列表(queryAssets)
#### 请求参数

|名称|类型|长度|是否必填|说明|
|--|--|--|--|--|
|jsonrpc  |String  |32|Y  |指定JSON-RPC协议版本的字符串，必须准确写为“2.0” |
|method |String  |32|Y  |要调用方法名称的字符串， |
|id |String  |32|Y  |已建立客户端的唯一标识id，值必须包含一个字符串、数值或NULL空值。如果不包含该成员则被认定为是一个通知。该值一般不为NULL，若为数值则不应该包含小数。 |
|params |JSONObject  |32|N  |调用方法所需要的结构化参数值，该成员参数可以被省略。 |

#### 请求参数样例
```
{
    "jsonrpc": "2.0",
    "method": "queryAssets",
    "id": "1",
    "params": {
    }
}
```

#### 响应结果
|属性|类型|描述|
|--|--|--|
|assetList |String  |参数集合  |
|status |String  |状态：0:正常 1:冻结  |

**assetList详细说明**:
|属性|类型|描述|
|--|--|--|
|assetCode|String  |资产简称（唯一）  |
|fullLogoUrl |String  |图标  |
|assetName |String  |资产名称  |
|canDeposit |bool |充值状态：true-开启，false-关闭  |
|canWithdraw |bool |提现状态：true-开启，false-关闭  |
|amountUsable |String  |资产可用余额  |
|amountFrozen |String  |资产冻结余额  |
|amountAll |String  |资产总余额  |

#### 响应结果样例
```
{
    "jsonrpc": "2.0",
    "method": "queryAssets",
    "result": {
        "status": 0,
        "assetList": [
            {
                "assetCode": "CLV",
                "fullLogoUrl": "https://cdn.superwalletcustody.space/coin-icons/86.png",
                "assetName": "CLV",
                "canDeposit": true,
                "canWithdraw": true,
                "amountUsable": "65.068000000000000000",
                "amountFrozen": "0",
                "amountAll": "65.068000000000000000"
            },
            {
                "assetCode": "BNB",
                "fullLogoUrl": "https://cdn.superwalletcustody.space/coin-icons/1.png",
                "assetName": "BNB",
                "canDeposit": false,
                "canWithdraw": false,
                "amountUsable": "31.068000000000000000",
                "amountFrozen": "21.068000000000000000",
                "amountAll": "52.136000000000000000"
            }
        ]
    },
    "id": 7030,
    "error": null
}
```

### 查询钱包下指定资产详情(queryAssetByCode)
#### 请求参数

|名称|类型|长度|是否必填|说明|
|--|--|--|--|--|
|jsonrpc  |String  |32|Y  |指定JSON-RPC协议版本的字符串，必须准确写为“2.0” |
|method |String  |32|Y  |要调用方法名称的字符串， |
|id |String  |32|Y  |已建立客户端的唯一标识id，值必须包含一个字符串、数值或NULL空值。如果不包含该成员则被认定为是一个通知。该值一般不为NULL，若为数值则不应该包含小数。 |
|params |JSONObject  |32|N  |调用方法所需要的结构化参数值，该成员参数可以被省略。 |

**params参数详情**

|名称|类型|长度|是否必填|说明|
|--|--|--|--|--|
|assetCode   |String  |32|Y  |资产简称 |

#### 请求参数样例
```
{
    "jsonrpc": "2.0",
    "method": "queryAssetByCode",
    "id": 1,
    "params": {
          "assetCode":"BNB"
    }
}
```

#### 响应结果
|属性|类型|描述|
|--|--|--|
|assetCode|String  |资产简称（唯一）  |
|fullLogoUrl |String  |图标  |
|assetName |String  |资产名称  |
|canDeposit |bool |充值状态：true-开启，false-关闭  |
|canWithdraw |bool |提现状态：true-开启，false-关闭  |
|amountUsable |String  |资产可用余额  |
|amountFrozen |String  |资产冻结余额  |
|amountAll |String  |资产总余额  |
|coinList |String  |集合参数  |

**coinList参数说明**
|属性|类型|描述|
|--|--|--|
|network |String  |主网类型:OMNI/ERC20/TRC20/BEP20  |
|chainCoin |String  |主网币  |
|displayDecimals |Integer  |显示精度  |
|coinAlias |String   |币种别名  |
|coinCode |String   |币种简称  |
|amountUsable |String   |币种可用余额  |
|amountFrozen |String   |币种冻结余额  |
|amountAll |String   |币种冻结余额  |
|canDeposit |bool   |充值状态：true-开启，false-关闭  |
|canWithdraw |bool   |提现状态：true-开启，false-关闭  |

#### 响应结果样例
```
{
    "jsonrpc": "2.0",
    "method": "queryAssetByCode",
    "result": {
        "assetCode": "BNB",
        "fullLogoUrl": "https://cdn.superwalletcustody.space/coin-icons/1.png",
        "assetName": "BNB",
        "canDeposit": false,
        "canWithdraw": false,
        "amountUsable": "31.068000000000000000",
        "amountFrozen": "21.068000000000000000",
        "amountAll": "52.136000000000000000",
        "coinList": [
            {
                "network": "BEP20",
                "chainCoin": "BSC",
                "displayDecimals": 4,
                "coinAlias": "Binance Smart Chain(BSC)",
                "coinCode": "BNB_BSC",
                "amountUsable": null,
                "amountFrozen": null,
                "amountAll": null,
                "canDeposit": false,
                "canWithdraw": false
            },
            {
                "network": "BSC",
                "chainCoin": "BSC",
                "displayDecimals": 5,
                "coinAlias": "BSC",
                "coinCode": "BSC",
                "amountUsable": "31.068000000000000000",
                "amountFrozen": "21.068000000000000000",
                "amountAll": "52.136000000000000000",
                "canDeposit": false,
                "canWithdraw": false
            }
        ]
    },
    "id": 6003,
    "error": null
}
```

### 查询钱包下币种列表(queryCoins)
#### 请求参数
|名称|类型|长度|是否必填|说明|
|--|--|--|--|--|
|jsonrpc  |String  |32|Y  |指定JSON-RPC协议版本的字符串，必须准确写为“2.0” |
|method |String  |32|Y  |要调用方法名称的字符串， |
|id |String  |32|Y  |已建立客户端的唯一标识id，值必须包含一个字符串、数值或NULL空值。如果不包含该成员则被认定为是一个通知。该值一般不为NULL，若为数值则不应该包含小数。 |
|params |JSONObject  |32|N  |调用方法所需要的结构化参数值，该成员参数可以被省略。 |

#### 请求参数样例
~~~
{
    "jsonrpc": "2.0",
    "method": "queryCoins",
    "id": 1,
    "params": {
    }
}
~~~

#### 响应结果
|属性|类型|描述|
|--|--|--|
|assetCode |String  |资产简称（唯一）  |
|fullLogoUrl |String  |图标  |
|coinCode |String  |币种简称（唯一）  |
|coinName |String  |币种名称  |
|coinAlias |String  |币种别名  |
|networkName |String  |网络名称  |
|decimals |Long  |币种精度  |
|displayDecimals |String  |展示精度  |
|canDeposit |bool  |充值状态：true-开启，false-关闭  |
|canWithdraw |bool  |提现状态：true-开启，false-关闭  |
|network |String  |主网类型:OMNI/ERC20/TRC20/BEP20  |
|chainCoin |String  |主网币  |
|feeCoin |String  |手续费币种  |
|feeBusiness |String  |业务手续费(具体数量)  |
|feeTransaction |String  |交易矿工费  |
|withdrawMin |String  |币种最小提币额  |
|depositMin |String  |币种最小充值额  |
|withdrawMax |String  |币种单笔最大提币额  |
|tokenAddress |String  |币种可能有的合约地址 (主链币为null)  |
|isToken |bool |是子币  |
|isMemo |bool |判断是否有memo  |
|memoRegex |String  |memo正则  |
|chainType |String  |共享地址链类型:（ERC20，BEP20）= ETH|
|confirmations |Long  |区块确认数  |
|amountUsable |String  |币种可用余额  |
|amountFrozen |String  |币种冻结余额  |
|amountAll |String  |币种总余额  |
|addressRegex |String  |地址正则  |
|label |String  |标签  |

#### 响应结果样例
```
{
    "jsonrpc": "2.0",
    "method": "queryCoins",
    "result": [
        {
            "assetCode": "CLV",
            "fullLogoUrl": "https://cdn.superwalletcustody.space/coin-icons/86.png",
            "coinCode": "CLV",
            "coinName": "CLV",
            "coinAlias": "CLV",
            "networkName": "",
            "decimals": 18,
            "displayDecimals": 8,
            "network": "CLV",
            "chainCoin": "CLV",
            "feeCoin": "CLV",
            "feeBusiness": "0.001000000000000000",
            "withdrawMin": 0.020000000000000000,
            "depositMin": 0.020000000000000000,
            "withdrawMax": 111111111111.000000000000000000,
            "tokenAddress": "CLV",
            "isToken": false,
            "isMemo": false,
            "memoRegex": "",
            "chainType": "CLV",
            "confirmations": null,
            "addressRegex": "^[5][a-km-zA-HJ-NP-Z1-9]{46,48}$",
            "label": "",
            "amountUsable": "65.068000000000000000",
            "amountFrozen": null,
            "amountAll": "65.068000000000000000",
            "canDeposit": true,
            "canWithdraw": true
        },
        {
            "assetCode": "BNB",
            "fullLogoUrl": "https://cdn.superwalletcustody.space/coin-icons/1.png",
            "coinCode": "BSC",
            "coinName": "BSC",
            "coinAlias": "BSC",
            "networkName": "Binance Smart Chain(BSC)",
            "decimals": 18,
            "displayDecimals": 5,
            "network": "BSC",
            "chainCoin": "BSC",
            "feeCoin": "BSC",
            "feeBusiness": "0.010000000000000000",
            "withdrawMin": 0.020000000000000000,
            "depositMin": 0.010000000000000000,
            "withdrawMax": 100.000000000000000000,
            "tokenAddress": "",
            "isToken": false,
            "isMemo": true,
            "memoRegex": "12121222",
            "chainType": "ETH",
            "confirmations": 0.020000000000000000,
            "addressRegex": "^0x[a-fA-F0-9]{40}$",
            "label": "tag",
            "amountUsable": "31.068000000000000000",
            "amountFrozen": "21.068000000000000000",
            "amountAll": "52.136000000000000000",
            "canDeposit": false,
            "canWithdraw": false
        }
    ],
    "id": 1074,
    "error": null
}
```

### 查询钱包下指定币种详情(queryCoinByCode)
#### 请求参数
|名称|类型|长度|是否必填|说明|
|--|--|--|--|--|
|jsonrpc  |String  |32|Y  |指定JSON-RPC协议版本的字符串，必须准确写为“2.0” |
|method |String  |32|Y  |要调用方法名称的字符串， |
|id |String  |32|Y  |已建立客户端的唯一标识id，值必须包含一个字符串、数值或NULL空值。如果不包含该成员则被认定为是一个通知。该值一般不为NULL，若为数值则不应该包含小数。 |
|params |JSONObject  |32|N  |调用方法所需要的结构化参数值，该成员参数可以被省略。 |

**params参数详情**
|名称|类型|长度|是否必填|说明|
|--|--|--|--|--|
|coinCode  |String  |32|Y  |币种简称 |

#### 请求参数样例:

```json
{
    "jsonrpc": "2.0",
    "method": "queryCoinByCode",
    "id": 1,
    "params": {
        "coinCode":"BSC"
    }
}
```

#### 响应结果:

|**属性**|**类型**|**含义解释**|
|:----|:----|:----|
|assetCode|String|资产简称|
|fullLogoUrl|String|图标|
|coinCode|String|币种简称（唯一）|
|coinName|String|币种名称|
|coinAlias|String|币种别名|
|networkName|String|网络名称|
|decimals|String|币种精度|
|displayDecimals|String|展示精度|
|canDeposit|bool|充值状态：true-开启，false-关闭|
|canWithdraw|bool|提现状态：true-开启，false-关闭|
|network|String|主网类型:OMNI/ERC20/TRC20/BEP20|
|chainCoin|String|主网币|
|feeCoin|String|手续费币种|
|feeBusiness|String|业务手续费(具体数量)|
|feeTransaction|String|交易矿工费|
|withdrawMin|String|币种最小提币额|
|depositMin|String|币种最小充值额|
|withdrawMax|String|币种单笔最大提币额|
|tokenAddress|String|币种可能有的合约地址 (主链币为null)|
|isToken|bool|是子币|
|isMemo|bool|判断是否有memo|
|memoRegex|String|memo正则|
|chainType|String|共享地址链类型|
|confirmations|String|区块确认数|
|amountUsable|String|币种可用余额|
|amountFrozen|String|币种冻结余额|
|amountAll|String|币种总余额|
|addressRegex|String|地址正则|
|label|String|标签|

#### 响应结果样例:

```json
{
    "jsonrpc": "2.0",
    "method": "queryCoinByCode",
    "result": {
        "assetCode": "BNB",
        "fullLogoUrl": "https://cdn.superwalletcustody.space/coin-icons/1.png",
        "coinCode": "BSC",
        "coinName": "BSC",
        "coinAlias": "BSC",
        "networkName": "Binance Smart Chain(BSC)",
        "decimals": 18,
        "displayDecimals": 5,
        "network": "BSC",
        "chainCoin": "BSC",
        "feeCoin": "BSC",
        "feeBusiness": "0.010000000000000000",
        "withdrawMin": 0.020000000000000000,
        "depositMin": 0.010000000000000000,
        "withdrawMax": 100.000000000000000000,
        "tokenAddress": "",
        "isToken": false,
        "isMemo": true,
        "memoRegex": "12121222",
        "chainType": "ETH",
        "confirmations": 0.020000000000000000,
        "addressRegex": "^0x[a-fA-F0-9]{40}$",
        "label": "tag",
        "amountUsable": "31.068000000000000000",
        "amountFrozen": "21.068000000000000000",
        "amountAll": "52.136000000000000000",
        "canDeposit": false,
        "canWithdraw": false
    },
    "id": 8234,
    "error": null
}
```



