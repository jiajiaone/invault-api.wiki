# Error code

When an error occurs in invault, it will return the data in a unified format to the client

## Business error code
|error code|Meaning interpretation|
|:----|:----|
|02004|timeStamp Parameter is missing|
|02005|keyStr Parameter is missing|
|02006|keyStr parameter binding key does not exist|
|02007|Signature headers miss|
|02008|Signature verify fail|
|02009|Unable to get the requester ip address|
|02010|ip whitelist restriction|
|02011|Decryption failed|
|02012|Does not conform to the JSON-RPC parameter specification|
|02013|The method access ID is wrong|
|02014|Repeat request|
|02015|The keyStr parameter status does not support access|
|02050|keyStr绑定的钱包不存在|
|02051|资产信息不存在|
|02052|币种信息不存在|
|02053|地址信息不存在|
|02054|coinCode参数缺少|
|02055|assetCode参数缺少|
|02056|时间戳长度不正确|
|02057|参数格式不正确|
|02058|系统开小差了,请联系系统管理员|
|02059|用户绑定地址失败|
|02060|发起提币申请失败|

## 网络错误代码
|**HTTP错误代码**|**含义解释**|
|:----|:----|
|400|Bad Request|
|401|Unauthorized|
|403|Forbidden|
|404|Not Found|
|405|Method Not Allowed|
|406|Not Acceptable |
|429|Too Many Requests |
|500|Internal Server Error |
|503|Service Unavailable please try again later|