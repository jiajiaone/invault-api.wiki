# Agreement rules


|                     |                                                            |
| --------------------- | ------------------------------------------------------------ |
| Transmission method | To ensure transaction security, HTTPS transmission is used |
| Submission method   | Submit using POST method                                   |
| Data format         | The submitted and returned data are in JSON format         |
| Character encoding  | UTF-8 character encoding                                   |
| Signature Algorithm | RSA, see Signature Algorithm for details                   |

# Interface Description

The service description of the exchange API application,

In order to ensure security, the request parameters will be signed and verified

All request operations are unified request address and request method,

The specific request service is distinguished according to the access identifier and method parameter in the JSON-RPC specification parameters.

## Request address

{env}:Domain address

test environment：{env}/open/api/v1

Production Environment：{env}/open/api/v1

## Request method

POST

## Request parameters

**Header Params**


| Parameter name | Parameter type | Required or not | Description                                     |
| ---------------- | ---------------- | ----------------- | ------------------------------------------------- |
| timeStamp      | String         | Yes             | Timestamp (milliseconds)                        |
| keyStr         | String         | Yes             | Key string (returned by platform binding)       |
| sign           | String         | Yes             | Signature (see signature algorithm for details) |

**Body Params**


| Parameter name | Parameter type | Required or not | Description                                                                                                                                                                                                                                                                     |
| ---------------- | ---------------- | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| jsonrpc        | String         | Y               | A string specifying the version of the JSON-RPC protocol, which must be accurately written as "2.0"                                                                                                                                                                             |
| method         | String         | Y               | The string of the method name to be called,                                                                                                                                                                                                                                     |
| id             | String         | Y               | The unique identification id of the established client. The value must contain a string, a numeric value, or a NULL value. If the member is not included, it is considered a notice. The value is generally not NULL, if it is a numeric value, it should not contain decimals. |
| params         | JSONObject     | N               | The value of the structured parameter required to call the method. This member parameter can be omitted.                                                                                                                                                                        |

## keyStr details

keyStr is when binding the generated public key key to the corresponding wallet account in the API management of the application platform

The platform will generate the API Key ID for the keyStr of the interface request

## Return parameters

| Name    | Type       | Description                                                                                                                                                                                                                                                                     |
| --------- | ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| jsonrpc | String     | A string specifying the version of the JSON-RPC protocol, which must be accurately written as "2.0                                                                                                                                                                              |
| method  | String     | The string to call the method name                                                                                                                                                                                                                                              |
| id      | String     | The unique identification id of the established client. The value must contain a string, a numeric value, or a NULL value. If the member is not included, it is considered a notice. The value is generally not NULL, if it is a numeric value, it should not contain decimals. |
| result  | JSONObject | json returned after calling the method successfully                                                                                                                                                                                                                             |
| error   | JSONObject | Prompt message after the method fails to be called                                                                                                                                                                                                                              |

**Successful example**：

```json
{
    "jsonrpc": "2.0",
    "method": "queryAllAddress",
    "result": {
        "name": "Ternence"
    },
    "id": 5136,
    "error": null
}
```

**Failure example**：

```json
{
    "jsonrpc": "2.0",
    "method": "queryAllAddress",
    "result": null,
    "id": 2053,
    "error": {
        "code": "02012",
        "message": "The currency parameter cannot be empty"
    }
}
```

## Request example

**sample graph**:
![](https://uploader.shimo.im/f/rRKwwiQajpcYTKte.png!thumbnail?accessToken=eyJhbGciOiJIUzI1NiIsImtpZCI6ImRlZmF1bHQiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJhY2Nlc3NfcmVzb3VyY2UiLCJleHAiOjE2MzUzMjY5MTksImciOiJxWERwcERwcXZUQzlQWWdYIiwiaWF0IjoxNjM1MzI2NjE5LCJ1c2VySWQiOjcwNjg4NDI1fQ.vhvi12LTr9hRu1vBJFb8DenzYmLQQoe97raENe3LUsA)

body params

```json
{
    "id": 6191,
    "jsonrpc": "2.0",
    "method": "queryAssets",
    "params": {}
}
```

sample graph:
![](https://uploader.shimo.im/f/J62o8XeLkwoiC603.png!thumbnail?accessToken=eyJhbGciOiJIUzI1NiIsImtpZCI6ImRlZmF1bHQiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJhY2Nlc3NfcmVzb3VyY2UiLCJleHAiOjE2MzUzMjY5MTksImciOiJxWERwcERwcXZUQzlQWWdYIiwiaWF0IjoxNjM1MzI2NjE5LCJ1c2VySWQiOjcwNjg4NDI1fQ.vhvi12LTr9hRu1vBJFb8DenzYmLQQoe97raENe3LUsA)

# Interface details description

## Assets & Address

### Query the list of assets under the wallet (queryAssets)

#### Request parameters


| Name    | Type       | Length | Required | Description                                                                                                                                                                                                                                                                     |
| --------- | ------------ | -------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| jsonrpc | String     | 32     | Y        | A string specifying the version of the JSON-RPC protocol, which must be accurately written as "2.0"                                                                                                                                                                             |
| method  | String     | 32     | Y        | The string of the method name to be called,                                                                                                                                                                                                                                     |
| id      | String     | 32     | Y        | The unique identification id of the established client. The value must contain a string, a numeric value, or a NULL value. If the member is not included, it is considered a notice. The value is generally not NULL, if it is a numeric value, it should not contain decimals. |
| params  | JSONObject | 32     | N        | The value of the structured parameter required to call the method. This member parameter can be omitted.                                                                                                                                                                        |

#### Sample request parameters

```json
{
    "jsonrpc": "2.0",
    "method": "queryAssets",
    "id": "1",
    "params": {
    }
}
```

#### Response results


| Attribute | Type   | Description                 |
| ----------- | -------- | ----------------------------- |
| assetList | String | Parameter collection        |
| status    | String | Status: 0: normal 1: frozen |

**assetList detailed description**:


| Attribute    | Type   | Description                               |
| -------------- | -------- | ------------------------------------------- |
| assetCode    | String | Asset abbreviation (unique)               |
| fullLogoUrl  | String | Icons                                     |
| assetName    | String | asset name                                |
| canDeposit   | bool   | Deposit status: true-open, false-close    |
| canWithdraw  | bool   | Withdrawal status: true-open, false-close |
| amountUsable | String | Asset available balance                   |
| amountFrozen | String | Asset frozen balance                      |
| amountAll    | String | Total balance of assets                   |

#### Sample response results

```json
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

### Query the specified asset details under the wallet (queryAssetByCode)

#### Request parameters


| Name    | Type       | Length | Required | Description                                                                                                                                                                                                                                                                     |
| --------- | ------------ | -------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| jsonrpc | String     | 32     | Y        | A string specifying the version of the JSON-RPC protocol, which must be accurately written as "2.0"                                                                                                                                                                             |
| method  | String     | 32     | Y        | The string of the method name to be called,                                                                                                                                                                                                                                     |
| id      | String     | 32     | Y        | The unique identification id of the established client. The value must contain a string, a numeric value, or a NULL value. If the member is not included, it is considered a notice. The value is generally not NULL, if it is a numeric value, it should not contain decimals. |
| params  | JSONObject | 32     | N        | The value of the structured parameter required to call the method. This member parameter can be omitted.                                                                                                                                                                        |

**params parameter details**


| Name      | Type   | Length | Required | Description        |
| ----------- | -------- | -------- | ---------- | -------------------- |
| assetCode | String | 32     | Y        | Asset Abbreviation |

#### Request parameter sample

```json
{
    "jsonrpc": "2.0",
    "method": "queryAssetByCode",
    "id": 1,
    "params": {
          "assetCode":"BNB"
    }
}
```

#### Response results


| Attribute    | Type   | Description                               |
| -------------- | -------- | ------------------------------------------- |
| assetCode    | String | Asset abbreviation (unique)               |
| fullLogoUrl  | String | Icons                                     |
| assetName    | String | asset name                                |
| canDeposit   | bool   | Deposit status: true-open, false-close    |
| canWithdraw  | bool   | Withdrawal status: true-open, false-close |
| amountUsable | String | Asset available balance                   |
| amountFrozen | String | Asset frozen balance                      |
| amountAll    | String | Total balance of assets                   |
| coinList     | String | Set parameters                            |

**coinList parameter description**


| Attribute       | Type    | Description                               |
| ----------------- | --------- | ------------------------------------------- |
| network         | String  | Main network type:OMNI/ERC20/TRC20/BEP20  |
| chainCoin       | String  | Mainnet Coin                              |
| displayDecimals | Integer | Display accuracy                          |
| coinAlias       | String  | currency alias                            |
| coinCode        | String  | Currency abbreviation                     |
| amountUsable    | String  | currency available balance                |
| amountFrozen    | String  | Currency frozen balance                   |
| amountAll       | String  | Currency frozen balance                   |
| canDeposit      | bool    | Deposit status: true-open, false-close    |
| canWithdraw     | bool    | Withdrawal status: true-open, false-close |

#### Sample response results

```json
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

### Query the list of currencies in the wallet (queryCoins)

#### Request parameters


| Name    | Type       | Length | Required | Description                                                                                                                                                                                                                                                                     |
| --------- | ------------ | -------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| jsonrpc | String     | 32     | Y        | A string specifying the version of the JSON-RPC protocol, which must be accurately written as "2.0"                                                                                                                                                                             |
| method  | String     | 32     | Y        | The string of the method name to be called,                                                                                                                                                                                                                                     |
| id      | String     | 32     | Y        | The unique identification id of the established client. The value must contain a string, a numeric value, or a NULL value. If the member is not included, it is considered a notice. The value is generally not NULL, if it is a numeric value, it should not contain decimals. |
| params  | JSONObject | 32     | N        | The value of the structured parameter required to call the method. This member parameter can be omitted.                                                                                                                                                                        |

#### Request parameter sample

```json
{
    "jsonrpc": "2.0",
    "method": "queryCoins",
    "id": 1,
    "params": {
    }
}
```

#### Response results


| Attribute       | Type   | Description                                                                     |
| ----------------- | -------- | --------------------------------------------------------------------------------- |
| assetCode       | String | Asset abbreviation (unique)                                                     |
| fullLogoUrl     | String | Icons                                                                           |
| coinCode        | String | Currency abbreviation (unique)                                                  |
| coinName        | String | coin name                                                                       |
| coinAlias       | String | currency alias                                                                  |
| networkName     | String | Network Name                                                                    |
| decimals        | Long   | Currency precision                                                              |
| displayDecimals | String | Display accuracy                                                                |
| canDeposit      | bool   | Deposit status: true-open, false-close                                          |
| canWithdraw     | bool   | Withdrawal status: true-open, false-close                                       |
| network         | String | Main network type:OMNI/ERC20/TRC20/BEP20                                        |
| chainCoin       | String | Mainnet Coin                                                                    |
| feeCoin         | String | FeeCoin                                                                         |
| feeBusiness     | String | Business handling fee (specific quantity)                                       |
| feeTransaction  | String | Trading miner fee                                                               |
| withdrawMin     | String | Minimum withdrawal amount of currency                                           |
| depositMin      | String | Minimum deposit amount of currency                                              |
| withdrawMax     | String | Currency single maximum withdrawal amount                                       |
| tokenAddress    | String | The possible contract address of the currency (the main chain currency is null) |
| isToken         | bool   | Is a child currency                                                             |
| isMemo          | bool   | Determine whether there is memo                                                 |
| memoRegex       | String | memoRegex                                                                       |
| chainType       | String | Shared address chain type: (ERC20, BEP20) = ETH                                 |
| confirmations   | Long   | Block confirmations                                                             |
| amountUsable    | String | currency available balance                                                      |
| amountFrozen    | String | Currency frozen balance                                                         |
| amountAll       | String | Total currency balance                                                          |
| addressRegex    | String | Address Regex                                                                   |
| label           | String | label                                                                           |

#### Sample response results

```json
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

### Query the details of the specified currency under the wallet (queryCoinByCode)

#### Request parameters


| Name    | Type       | Length | Required | Description                                                                                                                                                                                                                                                                     |
| --------- | ------------ | -------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| jsonrpc | String     | 32     | Y        | A string specifying the version of the JSON-RPC protocol, which must be accurately written as "2.0"                                                                                                                                                                             |
| method  | String     | 32     | Y        | The string of the method name to be called,                                                                                                                                                                                                                                     |
| id      | String     | 32     | Y        | The unique identification id of the established client. The value must contain a string, a numeric value, or a NULL value. If the member is not included, it is considered a notice. The value is generally not NULL, if it is a numeric value, it should not contain decimals. |
| params  | JSONObject | 32     | N        | The value of the structured parameter required to call the method. This member parameter can be omitted.                                                                                                                                                                        |

**params parameter details**


| Name     | Type   | Length | Required | Description       |
| ---------- | -------- | -------- | ---------- | ------------------- |
| coinCode | String | 32     | Y        | Coin abbreviation |

#### Request parameter example:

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

#### Response result:


| **Attribute**   | **Type** | **Meaning Explanation**                                                         |
| :---------------- | :--------- | :-------------------------------------------------------------------------------- |
| assetCode       | String   | Asset Abbreviation                                                              |
| fullLogoUrl     | String   | Icon                                                                            |
| coinCode        | String   | Currency abbreviation (unique)                                                  |
| coinName        | String   | coin name                                                                       |
| coinAlias       | String   | currency alias                                                                  |
| networkName     | String   | Network Name                                                                    |
| decimals        | String   | Currency Precision                                                              |
| displayDecimals | String   | Display Accuracy                                                                |
| canDeposit      | bool     | Deposit status: true-open, false-close                                          |
| canWithdraw     | bool     | Withdrawal status: true-open, false-close                                       |
| network         | String   | Main network type: OMNI/ERC20/TRC20/BEP20                                       |
| chainCoin       | String   | Mainnet Coin                                                                    |
| feeCoin         | String   | FeeCoin                                                                         |
| feeBusiness     | String   | Business handling fee (specific quantity)                                       |
| feeTransaction  | String   | Trading miner fee                                                               |
| withdrawMin     | String   | Currency minimum withdrawal amount                                              |
| depositMin      | String   | Currency minimum deposit amount                                                 |
| withdrawMax     | String   | currency single maximum withdrawal amount                                       |
| tokenAddress    | String   | The possible contract address of the currency (the main chain currency is null) |
| isToken         | bool     | is a child currency                                                             |
| isMemo          | bool     | Judging whether there is memo                                                   |
| memoRegex       | String   | memoRegex                                                                       |
| chainType       | String   | Shared address chain type                                                       |
| confirmations   | String   | Block confirmations                                                             |
| amountUsable    | String   | currency available balance                                                      |
| amountFrozen    | String   | currency frozen balance                                                         |
| amountAll       | String   | currency total balance                                                          |
| addressRegex    | String   | Address Regex                                                                   |
| label           | String   | label                                                                           |

#### Sample response results:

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

### Query the currency address table (queryAddressesByCoinCode)

Business description: According to the currency, query the recharge address, sort according to the time of acquisition, in descending order;

#### **Request parameters:**


| **Name** | **Type**   | **Length** | **Required** | **Description**                                                                                                                                                                                                                                                                 |
| :--------- | :----------- | :----------- | :------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| jsonrpc  | String     | 32         | Y            | Specifies the string of the JSON-RPC protocol version, which must be accurately written as "2.0"                                                                                                                                                                                |
| method   | String     | 32         | Y            | The string of the method name to be called,                                                                                                                                                                                                                                     |
| id       | String     | 10         | Y            | The unique identification id of the established client. The value must contain a string, a numeric value, or a NULL value. If the member is not included, it is considered a notice. The value is generally not NULL, if it is a numeric value, it should not contain decimals. |
| params   | JSONObject |            | N            | The value of the structured parameter required to call the method. This member parameter can be omitted.                                                                                                                                                                        |

**params parameter details:**


| **Name** | **Type** | **Length** | **Required** | **Description**                                  |
| :--------- | :--------- | :----------- | :------------- | :------------------------------------------------- |
| coinCode | String   | 32         | Y            | coin token currency abbreviation                 |
| pageNum  | int      | 4          | N            | page number, default 1                           |
| pageSize | int      | 4          | N            | Number of rows per page;<br>Maximum/default 1000 |

#### Request parameter example:

```json
{
    "id":4763,
    "jsonrpc":"2.0",
    "method":"queryAddressesByCoinCode",
    "params":{
        "coinCode":"CLV"
    }
}
```

```json
{
    "jsonrpc":"2.0",
    "method":"queryAddresssByCoinCode",
    "id":1,
    "params":{
        "coinCode":"BSC",
        "pageSize":"100",
        "pageNum":"1"
    }
}
```

#### Response result:


| **Attribute** | **Type**  | **Meaning Explanation**        |
| :-------------- | :---------- | :------------------------------- |
| coinCode<br>  | String    | Currency abbreviation (unique) |
| addressList   | JsonArray | Address List                   |
| size          | int       | Total number of addresses      |
| total         | int       | Total Pages                    |
| pageNum       | int       | page number                    |
| pageSize      | int       | Number of pages                |

** address object **


| **Attribute** | **Type** | **Meaning Explanation** |
| :-------------- | :--------- | :------------------------ |
| If            | memo     | Stirng                  |
| address       | Stirng   | Address                 |

#### Response result sample:

```json
{
    "jsonrpc": "2.0",
    "method": "queryAddressesByCoinCode",
    "result": {
        "coinCode": "CLV",
        "addressList": [
            {
                "address": "5HejAfdWBh5voBx9FYBjtzXuK3YGfsEiteZqBQ6SghyBzrUK"
            },
            {
                "address": "5Fd1x5cNjKE3GkhGotHWPDEW7mrdcmB9AdjQ4PDUvWQwN5DP"
            },
            {
                "address": "5DC6vUJrjFrig5rdiUPWdnbruKNbovXbt3WdycK1zpe99LvF"
            },
            {
                "address": "5H4eMe6npkyNsb5xnysw4QESycDPLf6Dmvyrb2j9gpmbCNVP"
            },
            {
                "address": "5FcvLcqqnkxq2dPFHzXiLud9qinjxuzyDVDNHM3PDfBJLE14"
            },
            {
                "address": "5CoBiUFPGvwTxrV3rCduKApgoTg9XH1Esqnq5ed5nspWciKb"
            },
            {
                "address": "0x1b10b736cbc233bce60118178d02ecbba4c00000"
            },
            {
                "address": "5H4xdQQiBFKSGpm2mLQhoEQt9nPWdTUV9YN92NFpEVB5H5D9"
            },
            {
                "address": "5HQZCJcpnf8Uqd38hrXiureYKCZLNvAYXzxkE3Es6fmH5MfD"
            },
            {
                "address": "5EtiShd75EAreGyfQtUJb6YpgNDLeEmEo4oTGSPhMnYeWMeJ"
            }
        ],
        "pageNum": 1,
        "pageSize": 1000,
        "total": 10,
        "size": 1000
    },
    "id": 4763,
    "error": null
}
```

### Batch check address information (queryAddressesInfo)

Business description: Obtain address information and check the address, and the address data iv platform will return, if it does not belong to it, it will not return;

#### **Request parameters:**


| **Name** | **Type**   | **Length** | **Required** | **Description**                                                                                                                                                                                                                                                                 |
| :--------- | :----------- | :----------- | :------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| jsonrpc  | String     | 32         | Y            | Specifies the string of the JSON-RPC protocol version, which must be accurately written as "2.0"                                                                                                                                                                                |
| method   | String     | 32         | Y            | The string of the method name to be called,                                                                                                                                                                                                                                     |
| id       | String     | 10         | Y            | The unique identification id of the established client. The value must contain a string, a numeric value, or a NULL value. If the member is not included, it is considered a notice. The value is generally not NULL, if it is a numeric value, it should not contain decimals. |
| params   | JSONObject |            | N            | The value of the structured parameter required to call the method. This member parameter can be omitted.                                                                                                                                                                        |

**params parameter details:**


| **Name**    | **Type**  | **Required** | **Description**       |
| :------------ | :---------- | :------------- | :---------------------- |
| coinCode    | String    | Y            | Currency Abbreviation |
| addressList | JSONArray | Y            | Address Collection    |

**addressList parameter details:**


| **Name** | **Type** | **Required** | **Description** |
| :--------- | :--------- | :------------- | :---------------- |
| address  | String   | Y            | Address         |
| memo     | String   | N            | memo            |

#### Request parameter example:

```json
{
    "id":7415,
    "jsonrpc":"2.0",
    "method":"queryAddressesInfo",
    "params":{
        "addressList":[
            {
                "address":"0x1b10b736cbc233bce60118178d02ecbba4c00000",
                "memo":"123423423"
            },
            {
                "address":"n2GTZYadZnWtb3GausUiC8Gb5NsiKyywhy"
            },
            {
                "address":"TQcqykE9RcUajBqy1Thpmu9txyENfigVuv",
                "memo":""
            },
            {
                "address":"mo7PBDC68rRQ4K7vr5Gf5HDAWNKkojoitA",
                "memo":""
            }
        ],
        "coinCode":"CLV"
    }
}
```

#### Response result:


| **Attribute** | **Type**  | **Meaning Explanation** |
| :-------------- | :---------- | :------------------------ |
| coinCode      | String    | Currency Abbreviation   |
| addressList   | JsonArray | Address Collection      |

**addressList parameter details:**


| **Name** | **Type** | **Description** |
| :--------- | :--------- | :---------------- |
| address  | String   | Address         |
| memo     | String   | memo            |

#### Response result sample

```json
{
    "jsonrpc": "2.0",
    "method": "queryAddressesInfo",
    "result": [
        {
            "address": "0x1b10b736cbc233bce60118178d02ecbba4c00000",
            "memo": null
        },
        {
            "address": "TQcqykE9RcUajBqy1Thpmu9txyENfigVuv",
            "memo": null
        },
        {
            "address": "TQcqykE9RcUajBqy1Thpmu9txyENfigVuv",
            "memo": null
        },
        {
            "address": "TQcqykE9RcUajBqy1Thpmu9txyENfigVuv",
            "memo": null
        },
        {
            "address": "mo7PBDC68rRQ4K7vr5Gf5HDAWNKkojoitA",
            "memo": null
        }
    ],
    "id": 7415,
    "error": null
}
```

### Verify address legitimacy (checkAddress)

Description: This interface can be used to verify whether an address is a legal address, some coins need to verify whether Memo is legal (such as XRP, XLM)

#### **Request parameters:**


| **Name** | **Type**   | **Length** | **Required** | **Description**                                                                                                                                                                                                                                                                 |
| :--------- | :----------- | :----------- | :------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| jsonrpc  | String     | 32         | Y            | Specifies the string of the JSON-RPC protocol version, which must be accurately written as "2.0"                                                                                                                                                                                |
| method   | String     | 32         | Y            | The string of the method name to be called,                                                                                                                                                                                                                                     |
| id       | String     | 10         | Y            | The unique identification id of the established client. The value must contain a string, a numeric value, or a NULL value. If the member is not included, it is considered a notice. The value is generally not NULL, if it is a numeric value, it should not contain decimals. |
| params   | JSONObject |            | N            | The value of the structured parameter required to call the method. This member parameter can be omitted.                                                                                                                                                                        |

**params parameter details:**


| **Name** | **Type** | **Length** | **Required** | **Description**       |
| :--------- | :--------- | :----------- | :------------- | :---------------------- |
| coinCode | String   | 32         | Y            | Currency Abbreviation |
| address  | String   | 128        | Y            | Address               |
| memo     | String   | 256        | N            | memo                  |

#### Request parameter example:

```json
{
    "id":1376,
    "jsonrpc":"2.0",
    "method":"checkAddress",
    "params":{
        "address":"0x4734537B23F023ccacCe02972084dc0102183834",
        "coinCode":"ETH",
        "memo":"52405934"
    }
}
```

#### Response result:


| **Attribute** | **Type** | **Meaning Explanation**                                                                                                                                                                       |
| :-------------- | :--------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| coinCode      | String   | Currency abbreviation (unique)                                                                                                                                                                |
| address       | String   | Only return valid addresses                                                                                                                                                                   |
| memo          | String   | memo/tage                                                                                                                                                                                     |
| status        | Integer  | 1: verification passed; 2: invalid address; 3: memo/tag invalid; 4: memo/tag must be filled in; 5: current address is not authorized for current assets; 6: current address is not activated; |

#### Response result sample

```json
{
    "jsonrpc": "2.0",
    "method": "checkAddress",
    "result": {
        "coinCode": "ETH",
        "address": null,
        "memo": "52405934",
        "status": 5
    },
    "id": 1376,
    "error": null
}
```

### Get deposit address (getDepositAddress)

Business description: get a new recharge address;

For memo currency, a new memo is returned every time

#### **Request parameters:**


| **Name** | **Type**   | **Length** | **Required** | **Description**                                                                                                                                                                                                                                                                 |
| :--------- | :----------- | :----------- | :------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| jsonrpc  | String     | 32         | Y            | Specifies the string of the JSON-RPC protocol version, which must be accurately written as "2.0"                                                                                                                                                                                |
| method   | String     | 32         | Y            | The string of the method name to be called,                                                                                                                                                                                                                                     |
| id       | String     | 10         | Y            | The unique identification id of the established client. The value must contain a string, a numeric value, or a NULL value. If the member is not included, it is considered a notice. The value is generally not NULL, if it is a numeric value, it should not contain decimals. |
| params   | JSONObject |            | N            | The value of the structured parameter required to call the method. This member parameter can be omitted.                                                                                                                                                                        |

**params parameter details:**


| **Name** | **Type** | **Length** | **Required** | **Description**                                                        |
| :--------- | :--------- | :----------- | :------------- | :----------------------------------------------------------------------- |
| coinCode | String   | 32         | Y            | Currency Abbreviation                                                  |
| limit    | long     | 13         | N            | Get the number of addresses;<br>The default is 1<br>The maximum is 100 |

#### Request parameter example:

```json
{
    "id":7909,
    "jsonrpc":"2.0",
    "method":"getDepositAddress",
    "params":{
        "coinCode":"CLV",
        "limit":2
    }
}
```

#### Response result:


| **Attribute** | **Type**  | **Meaning Explanation**        |
| :-------------- | :---------- | :------------------------------- |
| coinCode      | String    | Currency abbreviation (unique) |
| addressList   | JsonArray | Address Collection             |

**addressList object**


| **Attribute** | **Type** | **Meaning Explanation** |
| :-------------- | :--------- | :------------------------ |
| address       | String   | Address                 |
| If            | memo     | String                  |

#### Response result sample

```json
{
    "jsonrpc":"2.0",
    "method":"getDepositAddress",
    "result":{
        "coinCode":"CLV",
        "addressList":[
            {
                "address":"1Lt7VuDty2d3VwN71My4RafvNDZWutJMSZ"
            },
            {
                "address":"1Ay8VXxbJ5gkbmmFVMqF1SqnfP6BPdqu1N"
            }
        ]
    },
    "id":2053,
    "error":null
}

```

Example: return results for memo currency;

Business description: 1. XRP, XLM main address is shared by all users,

(For a single user XRP, XLM shares a memo);

2. Obtain the address and memo through the API to return a new memo, the custodian needs to be bound to the account, and the user needs to note that a single account needs to reuse a memo;
3. Get the address and memo through the page to return the memo of the account;

```json
{
    "jsonrpc":"2.0",
    "method":"getDepositAddress",
    "result":{
        "coinCode":"XRP",
        "addressList":[
            {
                "address":"rEtC4xAYJvtwDLJ9jZ4kHRHKbNoLLxSnfb",
                "memo": "1891539765"
            },
            {
                "address":"rEtC4xAYJvtwDLJ9jZ4kHRHKbNoLLxSnfb",
                "memo": "765438625"
            }
        ]
    },
    "id":2053,
    "error":null
}

```

## Withdrawal

### Initiate a withdrawal application (withdrawApply)

#### **Request parameters:**


| **Name**       | **Type** | **Length** | **Required** | **Description**                                                              |
| :--------------- | :--------- | :----------- | :------------- | :----------------------------------------------------------------------------- |
| requestOrderId | String   | 64         | Y            | Unique transaction ID (external order number)                                |
| coinCode       | String   | 32         | Y            | Currency abbreviation (unique)                                               |
| tokenAddress   | String   | 64         | N            | Contract address, if it is not a sub-asset, fill in the current currency     |
| address        | String   | 128        | Y            | Withdrawal address                                                           |
| memo           | String   | 256        | N            | Some currencies such as XRP, EOS<br> allow filling of secondary address tags |
| amount         | String   | 64         | Y            | specific quantity                                                            |
| timestamp      | Long     |            | Y            | Order Timestamp                                                              |

```json
{
    "id":2732,
    "jsonrpc":"2.0",
    "method":"withdrawApply",
    "params":{
        "address":"5DC6vUJrjFrig5rdiUPWdnbruKNbovXbt3WdycK1zpe99LvF",
        "amount":"1",
        "coinCode":"CLV",
         "tokenAddress":"CLV",
        "request_order_id":"unique_12345",
        "memo":"918303154",
        "timestamp":"123456789123"
    }
}
```

#### Response result:


| **Attribute**  | **Type** | **Meaning Explanation**                                                                    |
| :--------------- | :--------- | :------------------------------------------------------------------------------------------- |
| success        | boolean  | The application status is true success; false failure;                                     |
| message        | String   | message, return "" for successful application; "reason for failure" for failed application |
| requestOrderId | String   | Unique transaction ID (external order number)                                              |
| coinCode       | String   | Currency abbreviation (unique)                                                             |
| address        | String   | Withdrawal address                                                                         |
| memo           | String   | Some currencies such as XRP, EOS<br> allow filling of secondary address tags               |
| amount         | String   | specific amount                                                                            |
| timestamp      | Long     | Order Timestamp                                                                            |

```json
{
    "jsonrpc": "2.0",
    "method": "withdrawApply",
    "result": {
        "success": true,
        "message": null,
        "requestOrderId": "Q12345",
        "coinCode": "CLV",
        "address": "5DC6vUJrjFrig5rdiUPWdnbruKNbovXbt3WdycK1zpe99LvF",
        "memo": "918303154",
        "amount": "1",
        "timestamp": 1631527266688
    },
    "id": 8697,
    "error": null
}
```

### Obtain the withdrawal transaction details according to the requested order number (queryByReqOrderId)

#### **Request parameters:**


| **Name**       | **Type** | **Length** | **Required** | **Description**      |
| :--------------- | :--------- | :----------- | :------------- | :--------------------- |
| requestOrderId | String   | 64         | Y            | External Primary Key |

```json
{
    "id":3088,
    "jsonrpc":"2.0",
    "method":"queryByReqOrderId",
    "params":{
        "reqOrderId":"unique_12345"
    }
}
```

#### 响应结果:


| **Attribute**     | **Type** | **Meaning Explanation**                               |
| :------------------ | :--------- | :------------------------------------------------------ |
| custodyOrderId    | String   | Custody platform transaction unique ID                |
| requestOrderId    | String   | Unique transaction ID (external)                      |
| orderType         | enum     | Business order type                                   |
| orderStatus       | enum     | Order status: default, success, failure               |
| description       | String   | Order description                                     |
| orderTimeStamp    | String   | Order Time                                            |
| coinCode          | String   | Currency Abbreviation                                 |
| assetCode         | String   | Asset Abbreviation                                    |
| fromAddress       | String   | Outgoing Address                                      |
| toAddress         | String   | Transfer-in address (withdrawal address)              |
| amount            | String   | Withdrawal amount                                     |
| memo              | String   | Transaction memo (also called tag in some currencies) |
| transactionFee    | String   | On-chain handling fee                                 |
| feeCoin           | String   | FeeCoin                                               |
| orderFee          | String   | Business handling fee                                 |
| transactionHash   | String   | transaction hash                                      |
| transactionStatus | int      | Chain transaction status                              |
| transactionType   | String   | Chain transaction type                                |
| blockHeight       | Long     | Block height                                          |
| blockHash         | String   | Block Hash                                            |
| chainCoin         | String   | Chain currency                                        |
| tokenAddress      | String   | Sub-currency                                          |
| transactionIndex  | String   | Transaction Index                                     |

```json
{
    "jsonrpc": "2.0",
    "result": {
        "custodyOrderId": "O1421117489923751936",
        "requestOrderId": "unique_12345",
        "orderType": "withdraw",
        "orderStatus": 1,
        "description": null,
        "orderTimeStamp": null,
        "coinCode": "ETH",
        "assetCode": "ETH",
        "fromAddress": "5HjKrwc7okP3uQaRYLBevfgQiupfcz7g99gzw2VkbDNEbDvy",
        "toAddress": "5H1Ehz9o9bj8K9faxhE7Bxvf61adAVp3y7QZ8CK7fJgbbhxi",
        "amount": 8,
        "memo": "123456",
        "transactionFee": 0,
        "feeCoin": null,
        "orderFee": 0,
        "transactionHash": "0x869d061d9159b6ba6afd5e06da32cc571576a4b833162b544ff3d480c5fee07f",
        "transactionStatus": 1,
        "transactionType": null,
        "blockHeight": 1955496,
        "blockHash": "0x1b40913a952050d90879895422bac1309992c12d1520bacad4dabe9952567a6a",
        "chainCoin": "ETH",
        "tokenAddress": "test-1Ehz9o9bj8K9faxhE7Bxvf61adAVp3y7QZ8CK7fJgbbhxi",
        "transactionIndex": 5
    },
    "id": 3088,
    "error": null
}
```

## Transaction inquiry

### Get a list of confirmed transaction records by time query (transactions)

#### **Request parameters:**


| **Name**  | **Type**                  | **Length** | **Required** | **Description**                                                                                                                                            |
| :---------- | :-------------------------- | :----------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| coinCode  | String                    | 32         | N            | Currency abbreviation, all currencies will be returned if not passed                                                                                       |
| orderType | enum(deposit / withdraw;) | 32         | Y<br>        | order transaction type                                                                                                                                     |
| address   | String                    | 128        | N            | recharge (withdraw) address, all address records will be returned if it is not passed (address filtering)                                                  |
| beginTime | Long                      | 13         | N            | Start timestamp (milliseconds), if it is passed in, the transaction whose transaction confirmation time is less than or equal to this will not be returned |
| endTime   | Long                      | 13         | N            | End timestamp (milliseconds), if passed in, the transaction whose transaction confirmation time is greater than or equal to this will not be returned      |

```json
{
    "id":2041,
    "jsonrpc":"2.0",
    "method":"transactions",
    "params":{
        "address":"",
        "coinCode":"CLV",
        "orderType":"withdraw"
    }
}
```

#### Response result:

#### Deposit/Withdrawal


| **Attribute**     | **Type**                  | **Meaning Explanation**                                                                                                         |
| :------------------ | :-------------------------- | :-------------------------------------------------------------------------------------------------------------------------------- |
| custodyOrderId    | String                    | Custody platform transaction unique ID                                                                                          |
| coinCode          | String                    | Currency Abbreviation                                                                                                           |
| coinName          | String                    | coin name                                                                                                                       |
| assetCode         | String                    | Asset Abbreviation                                                                                                              |
| toAddress         | String                    | Recharge destination address (transfer-in address)                                                                              |
| addressSourceType | String                    | Source address type (on-chain; internal)                                                                                        |
| memo              | String                    | For some memo or tag currencies, return memo or tag string                                                                      |
| orderType         | enum (deposit / withdraw) | Business transaction type:<br>deposit-recharge order<br>withdraw-withdraw order                                                 |
| orderStatus       | enum(-1,0,1,2)            | Business transaction status:<br>-1-Pending review<br>0-In progress<br>1-Success<br>2-Failed                                     |
| orderTimestamp    | String                    | Transaction creation time (order time) date format date format                                                                  |
| endTime           | Long                      | Transaction end timestamp (milliseconds)                                                                                        |
| amount            | String                    | Recharge amount value (on-chain precision)                                                                                      |
| orderAmount       | String                    | Order Amount (Only Withdrawal Orders)                                                                                           |
| feeCoin           | String                    | Handling fee currency (only withdrawal order)                                                                                   |
| orderFee          | String                    | Handling fee amount (only withdrawal order)                                                                                     |
| transactionHash   | String                    | transaction hash                                                                                                                |
| blockHeight       | String                    | Block Height                                                                                                                    |
| blockHash         | String                    | Block Hash                                                                                                                      |
| chainCoin         | String                    | Chain currency                                                                                                                  |
| tokenAddress      | String                    | Sub-currency                                                                                                                    |
| timeStamp         | Long                      | Chain Timestamp                                                                                                                 |
| transactionStatus | int                       | Transaction status on the chain: 1-success on the chain, 1 failure on the chain, 2 rollback on the chain, 10 block confirmation |
| transactionIndex  | String                    | Transaction Index                                                                                                               |

```json
{
    "jsonrpc": "2.0",
    "method": "transactions",
    "result": [
        {
            "custodyOrderId": "O1421129840832020480",
            "coinCode": "CLV",
            "coinName": "CLV",
            "assetCode": null,
            "toAddress": "5FKqR6KFoG3XcyqTVRezQVKyzEPCyLVuvZsbDWj33KBuNFL2",
            "addressSourceType": null,
            "memo": null,
            "orderType": "withdraw",
            "orderStatus": "1",
            "orderTimestamp": null,
            "endTime": 1608008208820,
            "amount": "86.1",
            "transactionHash": null,
            "blockHeight": "null",
            "blockHash": null,
            "chainCoin": null,
            "tokenAddress": null,
            "timeStamp": 1608008208820,
            "transactionStatus": "null",
            "transactionIndex": "null"
        },
        {
            "custodyOrderId": "O1421130706578309120",
            "coinCode": "CLV",
            "coinName": "CLV",
            "assetCode": null,
            "toAddress": "5FiTarH9mB8nKLFgyjRDDENZSyVXYEzf1iGkbGBKYQU3p9QY",
            "addressSourceType": null,
            "memo": null,
            "orderType": "withdraw",
            "orderStatus": "1",
            "orderTimestamp": null,
            "endTime": 1608008208820,
            "amount": "88",
            "transactionHash": null,
            "blockHeight": "null",
            "blockHash": null,
            "chainCoin": null,
            "tokenAddress": null,
            "timeStamp": 1608008208820,
            "transactionStatus": "null",
            "transactionIndex": "null"
        }
    ],
    "id": 2041,
    "error": null
}
```

---

### Get confirmed transaction details based on the order number (transactionById)

#### **Request parameters:**


| **Name**         | **Type** | **Length** | **Required** | **Description** |
| :----------------- | :--------- | :----------- | :------------- | :---------------- |
| orderType        | String   | 16         | Y            | Order Type      |
| custody_order_id | String   | 64         | Y            | iv order number |

```json
{
    "id":9623,
    "jsonrpc":"2.0",
    "method":"transactionById",
    "params":{
        "custodyOrderId":"O1421117489923751936",
        "orderType":"deposit"
    }
}
```

#### Response result:


| **Attribute**     | **Type**                  | **Meaning Explanation**                                                                                                         |
| :------------------ | :-------------------------- | :-------------------------------------------------------------------------------------------------------------------------------- |
| custodyOrderId    | String                    | Custody platform transaction unique ID                                                                                          |
| coinCode          | String                    | Currency Abbreviation                                                                                                           |
| coinName          | String                    | coin name                                                                                                                       |
| assetCode         | String                    | Asset Abbreviation                                                                                                              |
| toAddress         | String                    | Recharge destination address (transfer-in address)                                                                              |
| addressSourceType | String                    | Source address type (on-chain; internal)                                                                                        |
| memo              | String                    | For some memo or tag currencies, return memo or tag string                                                                      |
| orderType         | enum (deposit / withdraw) | Business transaction type:<br>deposit-recharge order<br>withdraw-withdraw order                                                 |
| orderStatus       | enum(-1,0,1,2)            | Business transaction status:<br>-1-Pending review<br>0-In progress<br>1-Success<br>2-Failed                                     |
| orderTimestamp    | String                    | Transaction creation time (order time) date format date format                                                                  |
| endTime           | Long                      | Transaction end timestamp (milliseconds)                                                                                        |
| amount            | String                    | Actual amount value (precision on the chain)                                                                                    |
| orderAmount       | String                    | Order Amount (Only Withdrawal Orders)                                                                                           |
| feeCoin           | String                    | Handling fee currency (only withdrawal order)                                                                                   |
| orderFee          | String                    | Handling fee amount (only withdrawal order)                                                                                     |
| transactionHash   | String                    | transaction hash                                                                                                                |
| blockHeight       | String                    | Block Height                                                                                                                    |
| blockHash         | String                    | Block Hash                                                                                                                      |
| chainCoin         | String                    | Chain currency                                                                                                                  |
| tokenAddress      | String                    | Sub-currency                                                                                                                    |
| timeStamp         | Long                      | Chain Timestamp                                                                                                                 |
| transactionStatus | int                       | Transaction status on the chain: 1-success on the chain, 1 failure on the chain, 2 rollback on the chain, 10 block confirmation |
| transactionIndex  | String                    | Transaction Index                                                                                                               |

```json
{
    "jsonrpc": "2.0",
    "method": "transactionById",
    "result": {
        "custodyOrderId": "O1421117489923751936",
        "coinCode": "CLV",
        "coinName": "CLV",
        "assetCode": "CLV",
        "toAddress": "5FKqR6KFoG3XcyqTVRezQVKyzEPCyLVuvZsbDWj33KBuNFL2",
        "addressSourceType": null,
        "memo": null,
        "orderType": "deposit",
        "orderStatus": "1",
        "orderTimestamp": "null",
        "endTime": null,
        "amount": "88",
        "transactionHash": "0x1dc4b773621a372503135a60d28f090b6fecccdb8e7ed99604520df04c629b27",
        "blockHeight": null,
        "blockHash": "0xd8f814671a4592c572799bdc05a70273edeb950e077f63603a766936a454f100",
        "chainCoin": "CLV",
        "decimals": 18,
        "tokenAddress": null,
        "timeStamp": null,
        "transactionStatus": null,
        "transactionIndex": null
    },
    "id": 9623,
    "error": null
}
```

---

### Obtain confirmation transaction records through time query (pendingTransactions)

#### **Request parameters:**


| **Name**  | **Type**                  | **Length** | **Required** | **Description**                                                                                                                                            |
| :---------- | :-------------------------- | :----------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| coinCode  | String                    | 32         | N            | Currency abbreviation, all currencies will be returned if not passed                                                                                       |
| orderType | enum(deposit / withdraw;) | 32         | Y<br>        | order transaction type                                                                                                                                     |
| address   | String                    | 128        | N            | recharge (withdraw) address, all address records will be returned if not passed                                                                            |
| beginTime | Long                      | 13         | N            | Start timestamp (milliseconds), if it is passed in, the transaction whose transaction confirmation time is less than or equal to this will not be returned |
| endTime   | Long                      | 13         | N            | End timestamp (milliseconds), if passed in, the transaction whose transaction confirmation time is greater than or equal to this will not be returned      |

```json
{
    "id":4880,
    "jsonrpc":"2.0",
    "method":"pendingTransactions",
    "params":{
        "address":"",
        "beginTime":1234567890123,
        "coinCode":"CLV",
        "orderType":"withdraw"
    }
}
```

#### Response result:


| **Attribute**       | **Type**                  | **Meaning Explanation**                                                                                                         |
| :-------------------- | :-------------------------- | :-------------------------------------------------------------------------------------------------------------------------------- |
| custody_order_id    | String                    | Custody platform transaction unique ID                                                                                          |
| coinCode            | String                    | Currency Abbreviation                                                                                                           |
| coinName            | String                    | coin name                                                                                                                       |
| assetCode           | String                    | Asset Abbreviation                                                                                                              |
| toAddress           | String                    | Recharge destination address (transfer-in address)                                                                              |
| addressSourceType   | String                    | Source address type (on-chain; internal)                                                                                        |
| memo                | String                    | For some memo or tag currencies, return memo or tag string                                                                      |
| orderType           | enum (deposit / withdraw) | Business transaction type:<br>deposit-recharge order<br>withdraw-withdraw order                                                 |
| orderStatus         | enum(-1,0,1,2)            | Business transaction status                                                                                                     |
| orderTimestamp      | String                    | Trade creation time (order time) date format                                                                                    |
| endTime             | Long                      | Transaction end timestamp (milliseconds)                                                                                        |
| amount              | String                    | Actual amount value (precision on the chain)                                                                                    |
|                     |                           |                                                                                                                                 |
|                     |                           |                                                                                                                                 |
|                     |                           |                                                                                                                                 |
| transactionHash     | String                    | transaction hash                                                                                                                |
| blockHeight         | String                    | Block Height                                                                                                                    |
| blockHash           | String                    | Block Hash                                                                                                                      |
| chainCoin           | String                    | Chain currency                                                                                                                  |
| tokenAddress        | String                    | Sub-currency                                                                                                                    |
| timeStamp           | Long                      | Chain Timestamp                                                                                                                 |
| transactionStatus   | int                       | Transaction status on the chain: 1-success on the chain, 1 failure on the chain, 2 rollback on the chain, 10 block confirmation |
| transactionIndex    | String                    | Transaction Index                                                                                                               |
| confirmingThreshold | Int                       | Currency confirmation number threshold (may change dynamically)                                                                 |
| confirmedNum        | Int                       | confirmed number of currency                                                                                                    |

---

```json
{
    "jsonrpc": "2.0",
    "method": "pendingTransactions",
    "result": [
        {
            "custodyOrderId": "O1421117489923751936",
            "coinCode": "CLV",
            "coinName": null,
            "assetCode": "CLV",
            "toAddress": "5FKqR6KFoG3XcyqTVRezQVKyzEPCyLVuvZsbDWj33KBuNFL2",
            "addressSourceType": null,
            "memo": null,
            "orderType": "withdraw",
            "orderStatus": null,
            "orderTimestamp": null,
            "endTime": null,
            "amount": null,
            "transactionHash": "5",
            "blockHeight": null,
            "blockHash": "4",
            "chainCoin": "CLV",
            "tokenAddress": "TEST-5FKqR6KFoG3XcyqTVRezQVKyzEPCyLVuvZsbDWj33KBuNFL2",
            "timeStamp": null,
            "transactionStatus": null,
            "transactionIndex": null,
            "confirmingThreshold": 0,
            "confirmedNum": 0
        },
        {
            "custodyOrderId": "O1421139045840322560",
            "coinCode": "CLV",
            "coinName": null,
            "assetCode": "CLV",
            "toAddress": "5FKqR6KFoG3XcyqTVRezQVKyzEPCyLVuvZsbDWj33KBuNFL2",
            "addressSourceType": null,
            "memo": null,
            "orderType": "withdraw",
            "orderStatus": null,
            "orderTimestamp": null,
            "endTime": null,
            "amount": null,
            "transactionHash": "j",
            "blockHeight": null,
            "blockHash": "g",
            "chainCoin": null,
            "tokenAddress": null,
            "timeStamp": null,
            "transactionStatus": null,
            "transactionIndex": null,
            "confirmingThreshold": 0,
            "confirmedNum": 0
        },
        {
            "custodyOrderId": "O1425421598961172480",
            "coinCode": "CLV",
            "coinName": null,
            "assetCode": "CLV",
            "toAddress": "5G91wL8h5JDcGewZQ79VjT2hdUeCkN5Gy94xdVV2dMrW36R3",
            "addressSourceType": null,
            "memo": "ccc",
            "orderType": "withdraw",
            "orderStatus": null,
            "orderTimestamp": null,
            "endTime": null,
            "amount": null,
            "transactionHash": null,
            "blockHeight": null,
            "blockHash": null,
            "chainCoin": null,
            "tokenAddress": "CLV",
            "timeStamp": null,
            "transactionStatus": null,
            "transactionIndex": null,
            "confirmingThreshold": 0,
            "confirmedNum": 0
        }
    ],
    "id": 4880,
    "error": null
}
```

### Get confirmed transaction details based on id (pendingTransactionById)

#### **Request parameters:**


| **Name**         | **Type** | **Length** | **Required** | **Description**                               |
| :----------------- | :--------- | :----------- | :------------- | :---------------------------------------------- |
| orderType        | Sring    | 32         | Y            | Enumeration of deposit order/withdrawal order |
| custody_order_id | String   | 64         | Y            | IV order number                               |

```json
{
    "id":3264,
    "jsonrpc":"2.0",
    "method":"pendingTransactionById",
    "params":{
        "custodyOrderId":"O1421117489923751936",
        "orderType":"withdraw"
    }
}
```

#### Response result:

** Deposit/Withdrawal:**


| **Attribute**     | **Type** | **Meaning Explanation**                                                                                         |
| :------------------ | :--------- | :---------------------------------------------------------------------------------------------------------------- |
| custodyOrderId    | String   | Custody platform transaction unique ID                                                                          |
| coinCode          | String   | Currency Abbreviation                                                                                           |
| coinName          | String   | coin name                                                                                                       |
| assetCode         | String   | Asset Abbreviation                                                                                              |
| toAddress         | String   | Recharge destination address (transfer-in address)                                                              |
|                   | String   | Source address type (on-chain; internal)                                                                        |
| memo              | String   | For some memo or tag currencies, return memo or tag string                                                      |
| orderType         | enum     | Business transaction type:<br>deposit-recharge order<br>withdraw-withdrawal order                               |
| orderStatus       | enum     | Business transaction status:<br>-1-Pending review<br>0-In progress<br>1-Success<br>2-Failed                     |
| orderTimestamp    | String   | Trade creation time (order time) date format                                                                    |
| amount            | String   | Recharge amount value (on-chain precision)                                                                      |
| orderAmount       | String   | Order Amount (Only Withdrawal Orders)                                                                           |
| feeCoin           | String   | Handling fee currency (only withdrawal order)                                                                   |
| orderFee          | String   | Handling fee amount (only withdrawal order)                                                                     |
| transactionHash   | String   | transaction hash                                                                                                |
| blockHeight       | String   | Block Height                                                                                                    |
| blockHash         | String   | Block Hash                                                                                                      |
| chainCoin         | String   | Chain currency                                                                                                  |
| tokenAddress      | String   | Sub-currency                                                                                                    |
| timeStamp         | Long     | Chain Timestamp                                                                                                 |
| transactionStatus | int      | Chain transaction status                                                                                        |
| transactionIndex  | String   | Transaction Index                                                                                               |
| confirmations     | Long     | Number of block confirmations (threshold)                                                                       |
| confirmedNum      | Long     | Number of confirmed blocks: how many blocks have been confirmed, the latest height minus the transaction height |
| endTime           | String   | End Time                                                                                                        |
| decimals          | int      | chain precision                                                                                                 |

```json
{
    "jsonrpc": "2.0",
    "method": "pendingTransactionById",
    "result": {
        "custodyOrderId": "O1421117489923751936",
        "coinCode": "CLV",
        "coinName": "CLV",
        "assetCode": "CLV",
        "toAddress": "5FKqR6KFoG3XcyqTVRezQVKyzEPCyLVuvZsbDWj33KBuNFL2",
        "addressSourceType": null,
        "memo": null,
        "orderType": "withdraw",
        "orderStatus": "-1",
        "orderTimestamp": "1608008208833",
        "endTime": 1608008208833,
        "amount": "2",
        "transactionHash": "5",
        "blockHeight": null,
        "blockHash": "4",
        "chainCoin": "CLV",
        "tokenAddress": "TEST-5FKqR6KFoG3XcyqTVRezQVKyzEPCyLVuvZsbDWj33KBuNFL2",
        "timeStamp": null,
        "transactionStatus": null,
        "transactionIndex": null,
        "confirmedNum":0,
        "confirmations": 0,
        "decimals": 18
    },
    "id": 3264,
    "error": null
}
```

### Query transaction via txHash (transactionByTxHash)

#### **Request parameters:**


| **Name** | **Type** | **Length** | **Required** | **Description**                                                      |
| :--------- | :--------- | :----------- | :------------- | :--------------------------------------------------------------------- |
| coinCode | String   | 32         | Y            | Currency abbreviation, all currencies will be returned if not passed |
| txHash   | String   | 13         | Y            | Chain transaction hash                                               |

```json
{
    "jsonrpc":"2.0",
    "method":"transactionByTxHash",
    "id":1,
    "params":{
        "coinCode":"ETH",
        "txHash":"0x869d061d9159b6ba6afd5e06da32cc571576a4b833162b544ff3d480c5fee07f"
    }
}
```

#### Response result:


| **Attribute**     | **Type**                  | **Meaning Explanation**                                                                                                         |
| :------------------ | :-------------------------- | :-------------------------------------------------------------------------------------------------------------------------------- |
| custody_order_id  | String                    | Custody platform transaction unique ID                                                                                          |
| coinCode          | String                    | Currency Abbreviation                                                                                                           |
| coinName          | String                    | coin name                                                                                                                       |
| assetCode         | String                    | Asset Abbreviation                                                                                                              |
| toAddress         | String                    | Recharge destination address (transfer-in address)                                                                              |
| addressSourceType | String                    | Source address type (on-chain; internal)                                                                                        |
| memo              | String                    | For some memo or tag currencies, return memo or tag string                                                                      |
| orderType         | enum (deposit / withdraw) | Business transaction type:<br>deposit-recharge order<br>withdraw-withdraw order                                                 |
| orderStatus       | enum(-1,0,1,2)            | Business transaction status:<br>-1-Pending review<br>0-In progress<br>1-Success<br>2-Failed                                     |
| orderTimestamp    | String                    | Trade creation time (order time) date format time format                                                                        |
| endTime           | Long                      | Transaction end timestamp (milliseconds)                                                                                        |
| amount            | String                    | Actual amount value (precision on the chain)                                                                                    |
| orderAmount       | String                    | Order Amount (Only Withdrawal Orders)                                                                                           |
| feeCoin           | String                    | Handling fee currency (only withdrawal order)                                                                                   |
| orderFee          | String                    | Handling fee amount (only withdrawal order)                                                                                     |
| transactionHash   | String                    | transaction hash                                                                                                                |
| blockHeight       | String                    | Block Height                                                                                                                    |
| blockHash         | String                    | Block Hash                                                                                                                      |
| chainCoin         | String                    | Chain currency                                                                                                                  |
| decimals          | int                       | specific gravity precision                                                                                                      |
| tokenAddress      | String                    | Sub-currency                                                                                                                    |
| timeStamp         | Long                      | Chain Timestamp                                                                                                                 |
| transactionStatus | int                       | Transaction status on the chain: 1-success on the chain, 1 failure on the chain, 2 rollback on the chain, 10 block confirmation |
| transactionIndex  | String                    | Transaction Index                                                                                                               |

```json
{
    "jsonrpc": "2.0",
    "method": "transactionByTxHash",
    "result": {
        "custodyOrderId": "O1421138423309139968",
        "coinCode": "ETH",
        "coinName": "ETH",
        "assetCode": "ETH",
        "toAddress": "5H1Ehz9o9bj8K9faxhE7Bxvf61adAVp3y7QZ8CK7fJgbbhxi",
        "addressSourceType": null,
        "memo": "123456",
        "orderType": "withdraw",
        "orderStatus": "1",
        "orderTimestamp": "1608008208820",
        "endTime": 1608008208820,
        "amount": "8",
        "transactionHash": "0x869d061d9159b6ba6afd5e06da32cc571576a4b833162b544ff3d480c5fee07f",
        "blockHeight": null,
        "blockHash": "0x1b40913a952050d90879895422bac1309992c12d1520bacad4dabe9952567a6a",
        "chainCoin": "ETH",
        "decimals": 18,
        "tokenAddress": "test-1Ehz9o9bj8K9faxhE7Bxvf61adAVp3y7QZ8CK7fJgbbhxi",
        "timeStamp": null,
        "transactionStatus": null,
        "transactionIndex": null
    },
    "id": 6697,
    "error": null
}
```

### Get transaction block height (blockHeight)

#### **Request parameters:**


| **Name**  | **Type** | **Length** | **Required** | **Description**                                      |
| :---------- | :--------- | :----------- | :------------- | :----------------------------------------------------- |
| chainCoin | String   | 32         | N            | Mainnet coin, default not to fill in to get all data |

```json
{
    "jsonrpc":"2.0",
    "method":"blockHeight",
    "id":86,
    "params":{
    }
}
```

#### Response result:


| **Attribute** | **Type** | **Meaning Explanation** |
| :-------------- | :--------- | :------------------------ |
| coinCode      | String   | Currency Abbreviation   |
| blockHeight   | String   | Block Height            |
| chainCoin     | String   | Mainnet Coin            |

```
{
    "jsonrpc": "2.0",
    "method": "blockHeight",
    "result": [
        {
            "coinCode": "ETH",
            "blockHeight": "11258460",
            "chainCoin": "ETH"
        },
        {
            "coinCode": "USDT_ERC20",
            "blockHeight": "11258460",
            "chainCoin": "ETH"
        },
        {
            "coinCode": "BNB_BSC",
            "blockHeight": "13358248",
            "chainCoin": "BSC"
        },
        {
            "coinCode": "BTC",
            "blockHeight": "0",
            "chainCoin": "BTC"
        },
        {
            "coinCode": "USDT_TRC20",
            "blockHeight": "34641725",
            "chainCoin": "TRX"
        },
        {
            "coinCode": "TRX",
            "blockHeight": "34641725",
            "chainCoin": "TRX"
        },
        {
            "coinCode": "CLV",
            "blockHeight": "0",
            "chainCoin": "CLV"
        },
        {
            "coinCode": "BSC",
            "blockHeight": "13358248",
            "chainCoin": "BSC"
        },
        {
            "coinCode": "BTT",
            "blockHeight": "34641725",
            "chainCoin": "TRX"
        },
        {
            "coinCode": "JUST",
            "blockHeight": "34641725",
            "chainCoin": "TRX"
        },
        {
            "coinCode": "DOT",
            "blockHeight": "7568448",
            "chainCoin": "DOT"
        },
        {
            "coinCode": "WND",
            "blockHeight": "7865213",
            "chainCoin": "WND"
        },
        {
            "coinCode": "ATOM",
            "blockHeight": "7806558",
            "chainCoin": "ATOM"
        }
    ],
    "id": 86,
    "error": null
}
```

### Query transaction by BlockHeight (transactionByBlockHeight)

#### **Request parameters:**


| **Name**    | **Type** | **Length** | **Required** | **Description**                                                      |
| :------------ | :--------- | :----------- | :------------- | :--------------------------------------------------------------------- |
| coinCode    | String   | 32         | Y            | Currency abbreviation, all currencies will be returned if not passed |
| blockHeight | Long     | 13         | Y            | Block height on the chain                                            |

```json
{
    "jsonrpc":"2.0",
    "method":"transactionByBlockHeight",
    "id":1,
    "params":{
        "coinCode":"ETH",
        "blockHeight":13189073
    }
}
```

#### Response result:


| **Attribute**     | **Type**                  | **Meaning Explanation**                                                                                                         |
| :------------------ | :-------------------------- | :-------------------------------------------------------------------------------------------------------------------------------- |
| custody_order_id  | String                    | Custody platform transaction unique ID                                                                                          |
| coinCode          | String                    | Currency Abbreviation                                                                                                           |
| coinName          | String                    | coin name                                                                                                                       |
| assetCode         | String                    | Asset Abbreviation                                                                                                              |
| toAddress         | String                    | Recharge destination address (transfer-in address)                                                                              |
| addressSourceType | String                    | Source address type (on-chain; internal)                                                                                        |
| memo              | String                    | For some memo or tag currencies, return memo or tag string                                                                      |
| orderType         | enum (deposit / withdraw) | Business transaction type:<br>deposit-recharge order<br>withdraw-withdraw order                                                 |
| orderStatus       | enum(-1,0,1,2)            | Business transaction status:<br>-1-Pending review<br>0-In progress<br>1-Success<br>2-Failed                                     |
| orderTimestamp    | String                    | Trade creation time (order time) date format                                                                                    |
| endTime           | Long                      | Transaction end timestamp (milliseconds)                                                                                        |
| amount            | String                    | Actual amount value (precision on the chain)                                                                                    |
| orderAmount       | String                    | Order Amount (Only Withdrawal Orders)                                                                                           |
| feeCoin           | String                    | Handling fee currency (only withdrawal order)                                                                                   |
| orderFee          | String                    | Handling fee amount (only withdrawal order)                                                                                     |
| transactionHash   | String                    | transaction hash                                                                                                                |
| blockHeight       | String                    | Block Height                                                                                                                    |
| blockHash         | String                    | Block Hash                                                                                                                      |
| chainCoin         | String                    | Chain currency                                                                                                                  |
| decimals          | int                       | specific gravity precision                                                                                                      |
| tokenAddress      | String                    | Sub-currency                                                                                                                    |
| timeStamp         | Long                      | Chain Timestamp                                                                                                                 |
| transactionStatus | int                       | Transaction status on the chain: 1-success on the chain, 1 failure on the chain, 2 rollback on the chain, 10 block confirmation |
| transactionIndex  | String                    | Transaction Index                                                                                                               |

```json
{
    "jsonrpc": "2.0",
    "method": "transactionByBlockHeight",
    "result": {
        "custodyOrderId": "O1425074584968757248",
        "coinCode": "ETH",
        "coinName": "ETH",
        "assetCode": "ETH",
        "toAddress": "0x4734537B23F023ccacCe02972084dc0102183834",
        "addressSourceType": "transfer_out",
        "memo": "memo-test",
        "orderType": "deposit",
        "orderStatus": "1",
        "orderTimestamp": "1234567890123",
        "endTime": 1234567890123,
        "amount": "1",
        "transactionHash": "0x636d54821f9ef6e4332d6d23a6a4f8105aa03c952f645524d5321daafea49556",
        "blockHeight": null,
        "blockHash": "0x174af6b12a8d9e041914102751c27e3dd6d7d43b9dd7ebb55adbc481354d7b11",
        "chainCoin": "ETH",
        "decimals": 18,
        "tokenAddress": "address-test",
        "timeStamp": null,
        "transactionStatus": null,
        "transactionIndex": null
    },
    "id": 2320,
    "error": null
}
```
