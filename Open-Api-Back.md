**describe:**
When providing API services, in order to ensure the security of the content of the API call, and the counterparty business needs to use or integrate relevant data, the callback address can be configured.

Each wallet can add a set of callback address/type, fill in the callback address, the callback address must start with https:// domain name address, does not support custom ports.

# Callback address usage process

1. Set the callback address and verify it in Platform-API Management>API Callback, see the configuration instructions for details
2. For data security, the signature mechanism is still used in the request process. For details, see the signature algorithm-RSA
3. OpenApi push data, see the instructions for use and parameter descriptions for details

# Configuration instructions

Platform operation interface
// API callback interface

**Interface necessary instructions**

**invault Key**: The public key provided by the platform for signature verification

**invault Ip**: The ip address when the platform requests the callback address. The user can set his own IP security list according to the ip

**Callback type**: According to different businesses, the platform currently provides three types of operations

1. Withdrawal confirmation: for safety, reconfirm that the withdrawal order belongs to the user's system
2. Hash backfill: notify the user of the hash value of the order
3. Transaction notification: notification of the result of the current transaction operation (this notification will be sent when the withdrawal/recharge transaction is successful and rollback occurs.)

**Precautions**:

1. After adding the callback address, the status is not open, you need to click Verify, enter the page to verify the callback address, and the state is opened after the verification is passed.
2. The verification callback address will select different parameters according to the type of callback created, so when the user receives the body, the JSON format string is passed in by default.
3. When the platform verifies the callback, it needs to receive the correct return parameters, you can check the parameter description for details

# Parameter Description

## Withdrawal confirmation

**Description**: When there is a withdrawal request, it will request confirmation from your callback address, and return the specified result before proceeding with the withdrawal transaction.

If you do not receive a clear return, we will repeatedly push to you. After a certain number of times, the push will fail.

The status of the withdrawal transaction will be in the "waiting for the second confirmation callback" status,

You can find the record in API Management>AP Callback>API Callback Record on the Invault service web side and click to push again or contact Invault customer service.

For your safety, we recommend that you set this callback URL

The added callback URL should be a server isolated from the storage API Key private key (to prevent a single point of risk of one of the servers being compromised), such as an isolated risk control engine service, etc.;

### Request parameters


| Name            | Type   | Description                                                                    |
| ----------------- | -------- | -------------------------------------------------------------------------------- |
| externalOrderId | String | Unique ID of managed platform transaction                                      |
| assetCode       | String | Asset abbreviation                                                             |
| coinCode        | String | Coin abbreviation                                                              |
| createTime      | Long   | Create Time                                                                    |
| memo            | String | For some memo or tag currencies, return memo or tag string                     |
| orderAmount     | String | Order amount value (on-chain precision)                                        |
| orderNumber     | String | Order Number                                                                   |
| orderStatus     | enum   | Business transaction status:-1-Pending review 0-In progress 1-Success 2-Failed |
| orderType       | enum   | Business transaction type: deposit-recharge order withdraw-withdrawal order    |
| spaceNo         | String | Wallet Number                                                                  |
| toAddress       | String | Recharge destination address (transfer-in address)                             |

### Sample request parameters

```json
{
	"assetCode": "ETH",
	"coinCode": "ETH",
	"createTime": 1634626127000,
	"externalOrderId": "LXT123",
	"memo": "ee",
	"orderAmount": 0.000400000000000000,
	"orderNumber": "O1450353213868867584",
	"orderStatus": -1,
	"orderType": "withdraw",
	"spaceNo": "SP1450305044011286528",
	"toAddress": "0x9DEE6f0F707e4196Ff1353072382f2db5268D767"
}
```

## Hash backfill

**Description**: When the withdrawal transaction is broadcast to the chain, a Hash value will be backfilled.

If the broadcast fails after three consecutive broadcasts, but is packaged on the chain, after the order is successful,

The data order hash on the synchronization chain still needs a callback to notify the hash backfill.

### Request parameter


| Name             | Type   | Description                               |
| ------------------ | -------- | ------------------------------------------- |
| externalOrderId  | String | Unique ID of managed platform transaction |
| transactionHash  | String | transaction hash                          |
| transactionIndex | String | Offset                                    |
| fromAddress      | String | Source Address                            |

### Sample request parameters

```json
{
	"amount": 0.000300000000000000,
	"approveStatus": 0,
	"assetCode": "ETH",
	"blockHash": "0x1da7ebb2e6fc1944ee2d1eca06828380ba69faf5a5da2d7bff8da8910626e158",
	"blockHeight": 11258060,
	"coinCode": "ETH",
	"companyUuid": "4e26c571fcd442a18c83b7b2089412c0",
	"createTime": 1634626127000,
	"createUser": "1a470c5cc8dd405f95dd6b674c8d3660",
	"customerUuid": "1a470c5cc8dd405f95dd6b674c8d3660",
	"del": false,
	"externalOrderId": "LXT123",
	"feeCoin": "ETH",
	"id": 232,
	"memo": "ee",
	"operMemo": "System automatic approval",
	"operStatus": 2,
	"operTime": 1634628246000,
	"operUserNo": "Admin",
	"orderAmount": 0.000400000000000000,
	"orderFee": 0.000100000000000000,
	"orderNumber": "O1450353213868867584",
	"orderStatus": 1,
	"orderTime": 1634626127097,
	"orderType": "withdraw",
	"spaceNo": "SP1450305044011286528",
	"toAddress": "0x9DEE6f0F707e4196Ff1353072382f2db5268D767",
	"tradeType": "default_trade",
	"transactionFee": 0.000235300000000000,
	"transactionHash": "0x9d62e24e447a46ccd66e21780f3033d3b5e36eb490265aff04d870f2f43abff3",
	"transactionIndex": 15,
	"transactionStatus": 10,
	"updateTime": 1634628261000
}
```

## Transaction Notification

### Final notice of withdrawal

**Description**: For the news that the withdrawal transaction is successful, the IV system push adopts a strategy of at least one success,

Push withdrawal orders include on-chain orders and internal orders. When the counterparty receives the notification from the IV system,

You need to call the IV transaction query interface according to the specific Id field in it to confirm the correctness of the transaction, and you cannot rely on the notification interface to enter and exit the account.

#### Request parameters


| Name              | Type    | Description                                                                                                                |
| ------------------- | --------- | ---------------------------------------------------------------------------------------------------------------------------- |
| custodyOrderId    | String  | Custody platform transaction unique ID                                                                                     |
| coinCode          | String  | Coin abbreviation                                                                                                          |
| coinName          | String  | coin name                                                                                                                  |
| assetCode         | String  | Currency abbreviation                                                                                                      |
| coinCode          | String  | Asset Abbreviation                                                                                                         |
| toAddress         | String  | Recharge destination address (transfer-in address)                                                                         |
| addressSourceType | String  | Source address type (on-chain; internal)                                                                                   |
| memo              | String  | For some memo or tag currencies, return memo or tag string                                                                 |
| orderType         | enum    | Business transaction type: deposit-recharge order, withdraw-withdrawal order                                               |
| orderStatus       | enum    | Business transaction status: -1-Pending review, 0-In progress, 1-Success, 2-Failed                                         |
| orderTimestamp    | String  | Trade creation time (order time) date format                                                                               |
| endTime           | Long    | Transaction end timestamp (milliseconds)                                                                                   |
| amount            | String  | Withdrawal amount value (actual)                                                                                           |
| orderAmount       | String  | Order Amount                                                                                                               |
| feeCoin           | String  | FeeCoin                                                                                                                    |
| orderFee          | String  | Amount of handling fee                                                                                                     |
| transactionHash   | String  | transaction hash                                                                                                           |
| blockHeight       | String  | Block height                                                                                                               |
| blockHash         | String  | Block Hash                                                                                                                 |
| chainCoin         | String  | chain currency                                                                                                             |
| tokenAddress      | String  | Sub-currency                                                                                                               |
| timeStamp         | Long    | On-chain timestamp                                                                                                         |
| transactionStatus | Integer | On-chain transaction status: 1-success on-chain, 1-failed on-chain, 2-rollback on-chain, 10-block confirmation in progress |
| transactionIndex  | String  | Transaction Index                                                                                                          |
| fromAddress       | String  | Source Address                                                                                                             |

#### Sample request parameters

```json
{
	"amount": 0.009900000000000000,
	"approveStatus": 0,
	"assetCode": "ETH",
	"blockHash": "0x8aa7dab8959cf28a574b15c00412a4a931b06e070f15356a6d56cf5fc28f737d",
	"blockHeight": 11258093,
	"coinCode": "ETH",
	"companyUuid": "6b26671f089b422db88b6da1e7ce3f69",
	"createTime": 1634629466000,
	"createUser": "c0ef7dea47724f1ebeb1a89820083ba1",
	"customerUuid": "c0ef7dea47724f1ebeb1a89820083ba1",
	"del": false,
	"feeCoin": "ETH",
	"fromAddress": "0xfb91a25e3bc90e1ec15e919c3e2a6a06aff2b1ed",
	"id": 234,
	"memo": "",
	"operMemo": "System automatic approval",
	"operStatus": 2,
	"operTime": 1634629506000,
	"operUserNo": "Admin",
	"orderAmount": 0.010000000000000000,
	"orderFee": 0.000100000000000000,
	"orderNumber": "O1450367218171772928",
	"orderStatus": 1,
	"orderTime": 1634629465989,
	"orderType": "withdraw",
	"spaceNo": "SP1450353836207112192",
	"toAddress": "0x868d16B704D30713B521C0dA9165AAC0910Ea420",
	"tradeType": "default_trade",
	"transactionFee": 0.000241280000000000,
	"transactionHash": "0x9d62e24e447a46ccd66e21780f3033d3b5e36eb490265aff04d870f2f43abff3",
	"transactionIndex": 16,
	"transactionStatus": 1,
	"updateTime": 1634629542000
}
```

### Withdrawal rollback notice

**Description**: When a rollback occurs after the withdrawal order is successful, the IV system will push the business status and on-chain status of the order to the counterparty.

When the rollback order status is manually processed, it will be pushed back to the counterparty. The counterparty needs to process after receiving the notification of the rollback order

#### Request parameter


| Name              | Type    | Description                                                                                                                |
| ------------------- | --------- | ---------------------------------------------------------------------------------------------------------------------------- |
| custodyOrderId    | String  | Custody platform transaction unique ID                                                                                     |
| coinCode          | String  | Coin abbreviation                                                                                                          |
| coinName          | String  | coin name                                                                                                                  |
| assetCode         | String  | Currency abbreviation                                                                                                      |
| coinCode          | String  | Asset Abbreviation                                                                                                         |
| toAddress         | String  | Recharge destination address (transfer-in address)                                                                         |
| addressSourceType | String  | Source address type (on-chain; internal)                                                                                   |
| memo              | String  | For some memo or tag currencies, return memo or tag string                                                                 |
| orderType         | enum    | Business transaction type: deposit-recharge order, withdraw-withdrawal order                                               |
| orderStatus       | enum    | Business transaction status: -1-Pending review, 0-In progress, 1-Success, 2-Failed                                         |
| orderTimestamp    | String  | Trade creation time (order time) date format                                                                               |
| endTime           | Long    | Transaction end timestamp (milliseconds)                                                                                   |
| amount            | String  | Withdrawal amount value (actual)                                                                                           |
| orderAmount       | String  | Order Amount                                                                                                               |
| feeCoin           | String  | FeeCoin                                                                                                                    |
| orderFee          | String  | Amount of handling fee                                                                                                     |
| transactionHash   | String  | transaction hash                                                                                                           |
| blockHeight       | String  | Block height                                                                                                               |
| blockHash         | String  | Block Hash                                                                                                                 |
| chainCoin         | String  | chain currency                                                                                                             |
| tokenAddress      | String  | Sub-currency                                                                                                               |
| timeStamp         | Long    | On-chain timestamp                                                                                                         |
| transactionStatus | Integer | On-chain transaction status: 1-success on-chain, 1-failed on-chain, 2-rollback on-chain, 10-block confirmation in progress |
| transactionIndex  | String  | Transaction Index                                                                                                          |
| fromAddress       | String  | Source Address                                                                                                             |

#### Sample request parameters

```json
{
	"amount": 0.000300000000000000,
	"approveStatus": 0,
	"assetCode": "ETH",
	"blockHash": "0x1da7ebb2e6fc1944ee2d1eca06828380ba69faf5a5da2d7bff8da8910626e158",
	"blockHeight": 11258060,
	"chainCoin": "ETH",
	"coinCode": "ETH",
	"companyUuid": "4e26c571fcd442a18c83b7b2089412c0",
	"createTime": 1634626127000,
	"createUser": "1a470c5cc8dd405f95dd6b674c8d3660",
	"customerUuid": "1a470c5cc8dd405f95dd6b674c8d3660",
	"del": false,
	"externalOrderId": "LXT123",
	"feeCoin": "ETH",
	"fromAddress": "0xfb91a25e3bc90e1ec15e919c3e2a6a06aff2b1ed",
	"id": 232,
	"memo": "ee",
	"operMemo": "Block rollback causes manual processing",
	"operStatus": 4,
	"operTime": 1634628246000,
	"operUserNo": "Admin",
	"orderAmount": 0.000400000000000000,
	"orderFee": 0.000100000000000000,
	"orderNumber": "O1450353213868867584",
	"orderStatus": 1,
	"orderTime": 1634626127097,
	"orderType": "withdraw",
	"spaceNo": "SP1450305044011286528",
	"toAddress": "0x9DEE6f0F707e4196Ff1353072382f2db5268D767",
	"tradeType": "default_trade",
	"transactionFee": 0.000235300000000000,
	"transactionHash": "0xc92b32d7914e0bd24cc01c94c3d76b5fb285ecd57222c830d1a70efd53559ad6",
	"transactionIndex": 15,
	"transactionStatus": -1/0/1/2,
	"updateTime": 1634633173000
}
```

### Final notice of top-up

Description: For the message of successful recharge transaction, the IV system pushes the strategy of at least one success. Push recharge orders include on-chain orders and internal orders.

When the docking party receives the notification from the IV system, it needs to call the IV transaction query interface according to the specific Id field in it to confirm the correctness of the transaction, and it cannot rely on the notification interface for in and out of accounts.

#### Request parameter


| Name              | Type    | Description                                                                                                                |
| ------------------- | --------- | ---------------------------------------------------------------------------------------------------------------------------- |
| custodyOrderId    | String  | Custody platform transaction unique ID                                                                                     |
| coinCode          | String  | Coin abbreviation                                                                                                          |
| coinName          | String  | coin name                                                                                                                  |
| assetCode         | String  | Currency abbreviation                                                                                                      |
| coinCode          | String  | Asset Abbreviation                                                                                                         |
| toAddress         | String  | Recharge destination address (transfer-in address)                                                                         |
| addressSourceType | String  | Source address type (on-chain; internal)                                                                                   |
| memo              | String  | For some memo or tag currencies, return memo or tag string                                                                 |
| orderType         | enum    | Business transaction type: deposit-recharge order, withdraw-withdrawal order                                               |
| orderStatus       | enum    | Business transaction status: -1-Pending review, 0-In progress, 1-Success, 2-Failed                                         |
| orderTimestamp    | String  | Trade creation time (order time) date format                                                                               |
| endTime           | Long    | Transaction end timestamp (milliseconds)                                                                                   |
| amount            | String  | Withdrawal amount value (actual)                                                                                           |
| orderAmount       | String  | Order Amount                                                                                                               |
| feeCoin           | String  | FeeCoin                                                                                                                    |
| orderFee          | String  | Amount of handling fee                                                                                                     |
| transactionHash   | String  | transaction hash                                                                                                           |
| blockHeight       | String  | Block height                                                                                                               |
| blockHash         | String  | Block Hash                                                                                                                 |
| chainCoin         | String  | chain currency                                                                                                             |
| tokenAddress      | String  | Sub-currency                                                                                                               |
| timeStamp         | Long    | On-chain timestamp                                                                                                         |
| transactionStatus | Integer | On-chain transaction status: 1-success on-chain, 1-failed on-chain, 2-rollback on-chain, 10-block confirmation in progress |
| transactionIndex  | String  | Transaction Index                                                                                                          |
| fromAddress       | String  | Source Address                                                                                                             |

#### Sample request parameters

```json
{
	"amount": 0.001000000000000000,
	"approveStatus": 0,
	"assetCode": "ETH",
	"blockHash": "0x787ceb7fdbf560302b61a9e941c5ac6dbbb8defa6898fd8f6ef63da0474fbb8d",
	"blockHeight": 11258273,
	"chainCoin": "ETH",
	"coinCode": "ETH",
	"companyUuid": "4e26c571fcd442a18c83b7b2089412c0",
	"createTime": 1634634112000,
	"customerUuid": "1a470c5cc8dd405f95dd6b674c8d3660",
	"del": false,
	"entryStatus": 1,
	"fromAddress": "0x1aad273b323cd917128063b0e7a095cf578e65e8",
	"id": 104,
	"operStatus": 0,
	"orderNumber": "O1450386780896362496",
	"orderStatus": 1,
	"orderTime": 1634634563327,
	"orderType": "deposit",
	"spaceNo": "SP1450344270211842048",
	"toAddress": "0x5103b0c02dc6e910719cf2a50919e23cadbacacd",
	"tokenAddress": "-",
	"tradeType": "default_trade",
	"transactionFee": 0.000072750000000000,
	"transactionHash": "0x1ff6569e4a3a9a39b720758e4901426298ab580d11a3867c361d78b900b50501",
	"transactionIndex": 7,
	"transactionStatus": 1,
	"transactionType": "deposit",
	"transferType": "transfer_out",
	"updateTime": 1634636452000
}
```

### Recharge rollback notification

Description: When the recharge order is successfully rolled back, the IV system will push the business status and on-chain status of the order to the counterparty.

When the rollback order status is manually processed, it will be pushed back to the counterparty. The counterparty needs to process after receiving the notification of the rollback order

#### Request parameters


| Name              | Type    | Description                                                                                                                |
| ------------------- | --------- | ---------------------------------------------------------------------------------------------------------------------------- |
| custodyOrderId    | String  | Custody platform transaction unique ID                                                                                     |
| coinCode          | String  | Coin abbreviation                                                                                                          |
| coinName          | String  | coin name                                                                                                                  |
| assetCode         | String  | Currency abbreviation                                                                                                      |
| coinCode          | String  | Asset Abbreviation                                                                                                         |
| toAddress         | String  | Recharge destination address (transfer-in address)                                                                         |
| addressSourceType | String  | Source address type (on-chain; internal)                                                                                   |
| memo              | String  | For some memo or tag currencies, return memo or tag string                                                                 |
| orderType         | enum    | Business transaction type: deposit-recharge order, withdraw-withdrawal order                                               |
| orderStatus       | enum    | Business transaction status: -1-Pending review, 0-In progress, 1-Success, 2-Failed                                         |
| orderTimestamp    | String  | Trade creation time (order time) date format                                                                               |
| endTime           | Long    | Transaction end timestamp (milliseconds)                                                                                   |
| amount            | String  | Withdrawal amount value (actual)                                                                                           |
| orderAmount       | String  | Order Amount                                                                                                               |
| feeCoin           | String  | FeeCoin                                                                                                                    |
| orderFee          | String  | Amount of handling fee                                                                                                     |
| transactionHash   | String  | transaction hash                                                                                                           |
| blockHeight       | String  | Block height                                                                                                               |
| blockHash         | String  | Block Hash                                                                                                                 |
| chainCoin         | String  | chain currency                                                                                                             |
| tokenAddress      | String  | Sub-currency                                                                                                               |
| timeStamp         | Long    | On-chain timestamp                                                                                                         |
| transactionStatus | Integer | On-chain transaction status: 1-success on-chain, 1-failed on-chain, 2-rollback on-chain, 10-block confirmation in progress |
| transactionIndex  | String  | Transaction Index                                                                                                          |
| fromAddress       | String  | Source Address                                                                                                             |

#### Request parameter sample

```json
{
	"amount": 1.000000000000000000,
	"approveStatus": 0,
	"assetCode": "ETH",
	"blockHash": "0x174af6b12a8d9e041914102751c27e3dd6d7d43b9dd7ebb55adbc481354d7b11",
	"blockHeight": 13189073,
	"chainCoin": "ETH",
	"coinCode": "ETH",
	"companyUuid": "6cfc18d2262f4b08aa413bcc92074a37",
	"createTime": 1628599233000,
	"customerUuid": "c3c43604b67c4395bbf948a9dd2aaf5b",
	"del": false,
	"entryStatus": 0,
	"fromAddress": "0x4734537B23F023ccacCe02972084dc0102183834",
	"id": 7,
	"memo": "memo-test",
	"operMemo": "",
	"operStatus": 4,
	"operUserNo": "admin",
	"orderNumber": "O1425074584968757248",
	"orderStatus": 1,
	"orderTime": 1234567890123,
	"orderType": "deposit",
	"spaceNo": "A2w1",
	"toAddress": "0x4734537B23F023ccacCe02972084dc0102183834",
	"tokenAddress": "address-test",
	"tradeType": "default_trade",
	"transactionFee": 0E-18,
	"transactionHash": "0x636d54821f9ef6e4332d6d23a6a4f8105aa03c952f645524d5321daafea49556",
	"transactionIndex": 19,
	"transactionStatus": 2,
	"transactionType": "deposit",
	"transferType": "transfer_out",
	"updateTime": 1632555476000
}
```

### Recharge unconfirmed notification

Description: For messages in progress, the IV system will only push once, and will not rely on the counterparty to return results for repeated pushes.

To get the intermediate status (change in the number of confirmations) before the transaction is successful, you can get the block height interface request at https://shimo.im/docs/qXDppDpqvTC9PYgX#anchor-Ad9P.

#### Request parameters


| Name              | Type    | Description                                                                                                                |
| ------------------- | --------- | ---------------------------------------------------------------------------------------------------------------------------- |
| custodyOrderId    | String  | Custody platform transaction unique ID                                                                                     |
| coinCode          | String  | Coin abbreviation                                                                                                          |
| coinName          | String  | coin name                                                                                                                  |
| assetCode         | String  | Currency abbreviation                                                                                                      |
| coinCode          | String  | Asset Abbreviation                                                                                                         |
| toAddress         | String  | Recharge destination address (transfer-in address)                                                                         |
| addressSourceType | String  | Source address type (on-chain; internal)                                                                                   |
| memo              | String  | For some memo or tag currencies, return memo or tag string                                                                 |
| orderType         | enum    | Business transaction type: deposit-recharge order, withdraw-withdrawal order                                               |
| orderStatus       | enum    | Business transaction status: -1-Pending review, 0-In progress, 1-Success, 2-Failed                                         |
| orderTimestamp    | String  | Trade creation time (order time) date format                                                                               |
| endTime           | Long    | Transaction end timestamp (milliseconds)                                                                                   |
| amount            | String  | Withdrawal amount value (actual)                                                                                           |
| orderAmount       | String  | Order Amount                                                                                                               |
| feeCoin           | String  | FeeCoin                                                                                                                    |
| orderFee          | String  | Amount of handling fee                                                                                                     |
| transactionHash   | String  | transaction hash                                                                                                           |
| blockHeight       | String  | Block height                                                                                                               |
| blockHash         | String  | Block Hash                                                                                                                 |
| chainCoin         | String  | chain currency                                                                                                             |
| tokenAddress      | String  | Sub-currency                                                                                                               |
| timeStamp         | Long    | On-chain timestamp                                                                                                         |
| transactionStatus | Integer | On-chain transaction status: 1-success on-chain, 1-failed on-chain, 2-rollback on-chain, 10-block confirmation in progress |
| transactionIndex  | String  | Transaction Index                                                                                                          |
| fromAddress       | String  | Source Address                                                                                                             |

#### Sample request parameters

```json
{
	"amount": 0.001000000000000000,
	"approveStatus": 0,
	"assetCode": "ETH",
	"blockHash": "0x787ceb7fdbf560302b61a9e941c5ac6dbbb8defa6898fd8f6ef63da0474fbb8d",
	"blockHeight": 11258273,
	"chainCoin": "ETH",
	"coinCode": "ETH",
	"companyUuid": "4e26c571fcd442a18c83b7b2089412c0",
	"customerUuid": "1a470c5cc8dd405f95dd6b674c8d3660",
	"entryStatus": 0,
	"fromAddress": "0x1aad273b323cd917128063b0e7a095cf578e65e8",
	"id": 104,
	"operStatus": 0,
	"orderNumber": "O1450386780896362496",
	"orderStatus": 0,
	"orderTime": 1634634563327,
	"orderType": "deposit",
	"spaceNo": "SP1450344270211842048",
	"toAddress": "0x5103b0c02dc6e910719cf2a50919e23cadbacacd",
	"tokenAddress": "-",
	"tradeType": "default_trade",
	"transactionFee": 0.000072750000000000,
	"transactionHash": "0x1ff6569e4a3a9a39b720758e4901426298ab580d11a3867c361d78b900b50501",
	"transactionIndex": 7,
	"transactionStatus": 1,
	"transactionType": "deposit"
}
```

### Request to return results

**Network communication success mark-200**
The rest are failures

**Business Success Logo**


| Name   | Type   | Description    |
| -------- | -------- | ---------------- |
| result | String | Return success |

```
{
    "result": "success"
}
```

**Business failure indicator**


| Name    | Type   | Description    |
| --------- | -------- | ---------------- |
| error   | String | Returns failed |
| message | String | Failure Reason |

```
{
    "error":"fail",
    "message":"fail messag"
}
```

### Usage example

Currently the platform only supports POST method access

```
@RestController
@RequestMapping("open")
public class OpenBackControlle {
    // Assuming that the platform generates the public key as follows
    public static final String PUBLICKEY = "MIIBIjANBgkqhkiG9w0BA.......";
  
    @PostMapping("/test")
    public void message(@RequestHeader String timeStamp,@RequestHeader String sign,@RequestBody String message){
       // Verify the signature --timeStamp: timestamp, sing is the signature, message: json string
        Boolean result = SignUtils.verifySign(message,sign,PUBLICKEY);
        System.out.println("Verification result:"+result);
        // The business logic can be executed below
    }
}
```

2.According to the example above, you can get access to Road King: https://domain name/open/test
Put it in the callback request address
