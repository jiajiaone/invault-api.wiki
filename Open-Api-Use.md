1. Welcome to the invault-api wiki!

# Description of docking process
1. **Generate key**，See the key generation instructions for details
2. **Request data endorsement**， see the signature algorithm-RSA
3. The data needs to comply with the JSON-RPC 2.0 specification
4. **Apply for Api-key and bind the public key in the generated key**
5. Follow the request instructions and interface details to access the interface
6. Docking access interface sequence, see transaction sequence diagram for details

# Key generation instructions
In order to ensure the security of accounts and assets, the request interface parameters need to use signature means to ensure security,
The signature needs to generate a public-private key pair.

1. Download tool SDK-java-sdk-v1，[download link](https://github.com/jiajiaone/invault-api/blob/main/java-sdk-v1.jar)
2. Load into the project and use the RSAUtils.genKeyPair method in the tool class to generate public and private keys

Example of key generation in sdk:**For details, see the GenerateDemo class in the SDK**

```
public class GenerateDemo {
    public static void main(String[] args) {
        // 1.Generate a public-private key pair, just generate it once
        Map<String,String> keyMap = RSAUtils.genKeyPair();
        // Obtain the private key, which is used to encrypt information
        String privateKey = keyMap.get("privateKey");
        System.out.println("The randomly generated private key is:" + privateKey);
        // Obtain the public key for platform binding
        String publicKey = keyMap.get("publicKey");
        System.out.println("The randomly generated public key is:" + publicKey);
    }
}
```

# Signature algorithm - RSA
The Invault platform uses RSA technology to use the generated public and private keys for signature verification to ensure the security of the data transmission process.

1. privateKey - Private key signature
2. publicKey - Public key verification

Example of endorsement in sdk:**see the SignDemo class in the SDK**
```
    public static void main(String[] args) {
        // String
        String data = "Data that needs to be signed";

        // Generate signature - privateKey is the generated private key
        String sign = SignUtils.sign(privateKey,data);
        System.out.println("Generate signature:"+sign);

        // Verify signature-- 
        Boolean result = SignUtils.verifySign(data,sign,publicKey);
        System.out.println("Verification result:"+result);
    }
```


# JSON-RPC 2.0 specification
In order to maintain the data specification during the docking process, the JSON-RPC 2.0 specification is adopted,

Package methods and instructions for use have been provided in the tool SDK：**RPCResult**


Specification details can be seen，[Documentation manual](https://www.jsonrpc.org/specification)

# Examples of parameters required for docking

**see the ApplyDemo class in the SDK**

```
public class ApplyDemo {
    /**
     * Suppose the private key is generated as follows
     */
    private static String privateKey = "MIIEvQIBADANBgkqhkiG9w0BAQEFA...........";
    /**
     * After completing the api settings and saving the public key, the platform returns the key as follows
     */
    private static String keyStr = "83c846b2433348da837b3aeb2e76fea6";
    public static void main(String[] args) {
        // DemoMessage entity
        DemoMessage message = new DemoMessage();
        message.setName("xiaoming");
        message.setAge(18);
        message.setAddress("shanghai");
        
        // Comply with JSON-RPC 2.0, queryAssetList is the method of each interface
        RPCResult rpcResult = RPCResult.placeDate("queryAssets",message);
        
        // Convert to json string
        String data = JSON.toJSONString(rpcResult);
        
        System.out.println("header information~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~");
        Long timeStamp = SignUtils.getCurrentTimestamp();
        System.out.println("Current timestamp:"+ timeStamp);
        System.out.println("Platform return key:"+ keyStr);
        
        // Generate signature--
        String sign = SignUtils.sign(privateKey,data);
        System.out.println("Generate signature:"+sign);
        System.out.println("body information~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~");
        System.out.println("Normal parameters:"+data);
    }
}
```

# Transaction sequence diagram
## Recharge process
![](https://uploader.shimo.im/f/HWH7bYd1JrYM8glf.png!thumbnail?accessToken=eyJhbGciOiJIUzI1NiIsImtpZCI6ImRlZmF1bHQiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJhY2Nlc3NfcmVzb3VyY2UiLCJleHAiOjE2MzU0ODk1OTMsImciOiJXZ2NKeEhxZEpoM3Y4ZHc5IiwiaWF0IjoxNjM1NDg5MjkzLCJ1c2VySWQiOjcwNjg4NDI1fQ.zq2Xo9pjYADLR7UHBtymrwsE-RGRKDXtO2vpGAlk-go)

## Withdrawal process
![](https://uploader.shimo.im/f/CSkgtHEhpIkq1xk5.png!thumbnail?accessToken=eyJhbGciOiJIUzI1NiIsImtpZCI6ImRlZmF1bHQiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJhY2Nlc3NfcmVzb3VyY2UiLCJleHAiOjE2MzU0ODk1OTMsImciOiJXZ2NKeEhxZEpoM3Y4ZHc5IiwiaWF0IjoxNjM1NDg5MjkzLCJ1c2VySWQiOjcwNjg4NDI1fQ.zq2Xo9pjYADLR7UHBtymrwsE-RGRKDXtO2vpGAlk-go)


