# 1.使用须知
    本文默认读者掌握与Android相关的基本IDE使用以及基础编程知识，以Android Studio为例，详细说明腾讯下载SDK的接入以及使用方法。
## 1.1申请接入方标识
    使用SDK功能前，需要申请appKey和appSecret。appKey和appSecret用来标识接入方，识别接入方的身份，用于数据传输的校验，使SDK正常工作。
**申请接入方标识过程如下：**
- 1) 解压release版本APK包，在META-INF文件夹中获取CERT.RSA文件（META-INF/CERT.RSA）。
- 2) 使用签名计算工具sig.jar（附件提供）计算签名信息（jar&nbsp;-jar&nbsp;sig.jar&nbsp;CERT.RSA），截取计算后签名前半部分作为签名信息（前后以|分割）。

[签名截取](pics/sig.png)
- 3) 将包名以及签名信息通过邮件发送 nicknie@tencent.com 和 darrenlin@tencent.com ，后续会通过邮件的方式告知appKey和appSecret信息。邮件主题注明：产品名 + 省流量更新SDK appKey/appSecret申请