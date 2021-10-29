# Error code

When an error occurs in invault, it will return the data in a unified format to the client

## Business error code
|error code|Meaning interpretation|
|:----|:----|
|02004|TimeStamp Parameter is missing|
|02005|KeyStr Parameter is missing|
|02006|KeyStr parameter binding key does not exist|
|02007|Signature headers miss|
|02008|Signature verify fail|
|02009|Unable to get the requester ip address|
|02010|Ip whitelist restriction|
|02011|Decryption failed|
|02012|Does not conform to the JSON-RPC parameter specification|
|02013|The method access ID is wrong|
|02014|Repeat request|
|02015|The keyStr parameter status does not support access|
|02050|The wallet bound to keyStr does not exist|
|02051|Asset information does not exist|
|02052|Currency information does not exist|
|02053|Address information does not exist|
|02054|The coinCode parameter is missing|
|02055|The assetCode parameter is missing|
|02056|Timestamp length is incorrect|
|02057|Incorrect parameter format|
|02058|The system is out of order, please contact the system administrator|
|02059|User failed to bind address|
|02060|Failed to initiate a withdrawal application|

## Network error code
|**HTTP error code**|**Meaning interpretation**|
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