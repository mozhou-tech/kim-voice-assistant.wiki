## 背景

Kim大量使用了阿里云的服务，基于阿里云API访问机制和安全性，我们会使用阿里云子账号的`AccessKey`来实现智能设备对云端能力的访问。

## 开通子账号

### 账号权限

| 权限名称                 | 描述                            |
| ------------------------ | ------------------------------- |
| AliyunChatbotFullAccess  | 管理云小蜜的权限                |
| AliyunIOTFullAccess      | 管理阿里云物联网套件(IOT)的权限 |
| AliyunFCFullAccess       | 管理函数计算(FC)服务的权限      |
| AliyunFCInvocationAccess | 调用函数计算(FC)服务函数的权限  |
| AliyunOTSFullAccess      | 管理表格存储服务(OTS)的权限     |
| AliyunDyvmsFullAccess    | 管理语音服务(VMS)的权限         |

### 操作步骤

1. 访问子账号创建向导：https://ram.console.aliyun.com/#/user/list?guide
2. 输入子账号用户名（取名随意）
3. 根据第一节“账号权限”设置子账号权限
4. 下载并保存`AccessKey`备用

### 使用场景

Kim的`Iot Client`和`Remote Talk Server`安装配置时，都会用到`AccessKeyId`和`AccessKeySecret`。

在安装时，复制`setting-example.yaml`为`setting.yaml`，然后按注释说明在对应的位置填写`AccessKeyID`和AccessKeySecret。

```bash
aliyun:
  # 阿里云账号AK，（建议使用子账号，并赋予函数计算、IOT权限、表格存储权限）
  ak_id: ""   # <填写你的阿里云AccessKeyID>
  ak_secret: "" # <填写你的阿里云AccessKeySecret>
```

配置成功之后，Kim就具备访问阿里云上的资源和服务的权限。