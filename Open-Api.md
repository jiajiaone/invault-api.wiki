1. Welcome to the invault-api wiki!

# 对接流程说明
1. 生成密钥，详情可见密钥生成说明
2. 请求数据加签，详情可见签名算法-RSA
3. 其中数据需要符合JSON-RPC 2.0规范
4. 申请Api-key且绑定生成密钥中的公钥
5. 依照请求说明及接口详情说明访问接口
6. 对接访问接口顺序，详情可见交易时序图

# 密钥生成说明
为了保证账户及资产安全，请求接口参数需要使用签名手段保证安全，
其中签名需要生成公私密钥对。

1. 下载工具SDK-java-sdk-v1，[下载地址](https://github.com/jiajiaone/invault-api/blob/main/java-sdk-v1.jar)
2. 加载至项目中使用工具类中RSAUtils.genKeyPair方法生成公私钥

sdk中密钥生成示例:详情可以看sdk中GenerateDemo类

`

public class GenerateDemo {

    public static void main(String[] args) {

        // 1.生成公私密钥对,仅生成一次即可

        Map<String,String> keyMap = RSAUtils.genKeyPair();

        // 获取私钥，用于加密信息

        String privateKey = keyMap.get("privateKey");

        System.out.println("随机生成的私钥为:" + privateKey);

        // 获取公钥，用于平台绑定

        String publicKey = keyMap.get("publicKey");

        System.out.println("随机生成的公钥为:" + publicKey);

    }

}`







