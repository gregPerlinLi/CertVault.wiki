# 导出与安装

[English](Export-and-Install)

本页说明各种导出格式、如何把证书装到常见的服务器上，以及如何让设备信任你的根 CA。你可以导出自己能管理的 SSL 证书，以及可用 CA 的证书。CA 的私钥只有所有者和超级管理员能导出。

## 需要哪种文件

| 用途 | 导出内容 | 私钥 |
| --- | --- | --- |
| nginx、Apache | 完整链 | PEM |
| Tomcat、Java | 完整链，再合成为 PKCS#12 密钥库 | PEM |
| Windows、IIS | PFX，另加签发 CA 的证书 | 已包含在 PFX 中 |
| 让设备信任你的证书 | 根 CA 的**证书** | 绝不需要 |
| iPhone、iPad、Mac 上的客户端证书 | Apple 描述文件 | 已包含在描述文件中 |

## 导出

1. 打开 **SSL 证书**或 **CA 证书**，点击该行的**导出**。
2. 点击需要的证书格式；要导出私钥，则填写窗口下半部分。

![导出窗口，标出五个区域](images/export-dialog.zh.png)

1. 设备信任的根，仅在有多个选择时出现
2. 证书文件
3. 让 Apple 设备信任 CA 的描述文件
4. 私钥格式
5. 确认身份

### 证书文件

这些文件不含机密内容，不需要确认身份。

| 格式 | 内容 |
| --- | --- |
| 证书 | 只有这张证书，PEM 格式（Base64 文本） |
| 完整链 | 证书加上各级签发 CA，不含根证书。服务器一般用这个 |
| 完整链 + 根证书 | 同上，末尾再加根证书。只在软件明确要求时使用 |
| DER | 只有这张证书，二进制格式 |

文件以 UUID 命名，三种 PEM 文件的名称相同，下载后请立即改名。

> **注意：** 导出根 CA 时请点击**证书**。**完整链**不含根证书，对根 CA 来说得到的是空文件。

### 选择根证书

如果链中有 CA 经过[交叉签发](Cross-Signing-CN)，证书就可以通过不止一个根来验证，这时会出现**设备信任的根**。

![在默认的根和经交叉签发的根之间选择](images/export-anchor.zh.png)

选择客户端上已经安装的那个根。**默认**是该 CA 原本所属的根。这个选择对**完整链**和**完整链 + 根证书**有效。选项中的日期，是这条链上最早到期的 CA 证书的到期日。

### 私钥

1. 选择格式：**PEM**、**PFX (PKCS#12)** 或 **Apple 描述文件**。
2. 如果该格式支持密码，为文件设置密码。
3. 输入**账户密码**并点击导出按钮；或者点击**使用通行密钥确认**，验证后立即开始导出。

![用账户密码或通行密钥确认身份](images/export-passkey.zh.png)

账户添加通行密钥后才会出现对应的按钮，见[登录与通行密钥](Sign-In-and-Passkeys-CN)。既没有密码也没有通行密钥的账户，需要先设置其中一种。每次导出都会记入审计日志。

| 格式 | 内容 | 保护方式 |
| --- | --- | --- |
| PEM（`.key`） | 只有私钥，PKCS#8 格式 | 无。拿到文件的人都能使用私钥 |
| PFX（`.pfx`） | 证书和私钥，不含 CA | 你设置的 PFX 密码；不设密码则私钥不加密 |
| Apple 描述文件（`.mobileconfig`） | 证书和私钥，可附带 CA。仅限 SSL 证书，不支持 Ed25519 | 必须设置密码，安装时设备会要求输入 |

![PFX 选项，已打开兼容模式](images/export-pfx.zh.png)

PFX 默认用 AES-256 和 SHA-256 保护。**兼容模式**改用 3DES 和 SHA-1，适用于无法导入默认格式的旧版 Windows 和 macOS。这两种算法已经过时，请只在导入失败时使用，并设置强密码。

![带私钥的 Apple 描述文件选项](images/export-identity-profile.zh.png)

Apple 描述文件始终使用旧式加密，因为 macOS 钥匙串只能导入这种格式，所以同样要设置强密码。

## 安装到服务器

下面的示例使用这些文件：

- `www.example.com.pem`：SSL 证书的**完整链**
- `www.example.com.key`：以 **PEM** 导出的私钥
- `example-root-ca.pem`：根 CA 的**证书**

安装前先确认私钥与证书是一对，下面两条命令的输出应当相同：

```bash
openssl x509 -in www.example.com.pem -noout -pubkey | openssl sha256
openssl pkey -in www.example.com.key -pubout | openssl sha256
```

私钥只允许管理员读取：

```bash
sudo chown root:root www.example.com.key
sudo chmod 600 www.example.com.key
```

### nginx

```nginx
server {
    listen 443 ssl;
    server_name www.example.com;

    ssl_certificate     /etc/nginx/ssl/www.example.com.pem;
    ssl_certificate_key /etc/nginx/ssl/www.example.com.key;
}
```

检查配置，然后重新加载：

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### Apache

需要启用 `mod_ssl` 模块，在 Debian 和 Ubuntu 上执行 `sudo a2enmod ssl`。

```apache
<VirtualHost *:443>
    ServerName www.example.com
    SSLEngine on
    SSLCertificateFile    /etc/ssl/certvault/www.example.com.pem
    SSLCertificateKeyFile /etc/ssl/certvault/www.example.com.key
</VirtualHost>
```

`SSLCertificateFile` 直接使用完整链，不需要 `SSLCertificateChainFile`。用 `sudo apachectl configtest` 检查后重启 Apache。

### Tomcat 与其他 Java 服务器

CertVault 导出的 PFX 不包含签发 CA。请改用完整链生成密钥库，这样 Tomcat 才会发送整条证书链：

```bash
openssl pkcs12 -export -in www.example.com.pem -inkey www.example.com.key \
  -name www.example.com -out server.pfx
```

OpenSSL 会要求为密钥库设置密码。把文件复制到 Tomcat 的 `conf` 目录，并在 `conf/server.xml` 中加入：

```xml
<Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"
           SSLEnabled="true" scheme="https" secure="true">
    <SSLHostConfig>
        <Certificate certificateKeystoreFile="conf/server.pfx"
                     certificateKeystoreType="PKCS12"
                     certificateKeystorePassword="你的密码" />
    </SSLHostConfig>
</Connector>
```

旧软件只接受 JKS 格式时，可以转换：

```bash
keytool -importkeystore -srckeystore server.pfx -srcstoretype PKCS12 \
  -destkeystore server.jks -deststoretype JKS
```

### Windows 与 IIS

1. 以 **PFX (PKCS#12)** 格式导出证书，并设置密码。
2. 导出签发 CA 和根 CA 的**证书**，把两个文件的扩展名改为 `.crt`。
3. 以管理员身份打开 PowerShell，导入这三个文件：

```powershell
Import-Certificate -FilePath .\example-root-ca.crt -CertStoreLocation Cert:\LocalMachine\Root
Import-Certificate -FilePath .\issuing-ca.crt -CertStoreLocation Cert:\LocalMachine\CA
$password = Read-Host "PFX 密码" -AsSecureString
Import-PfxCertificate -FilePath .\www.example.com.pfx -CertStoreLocation Cert:\LocalMachine\My -Password $password
```

4. 在 IIS 管理器中选择网站，打开**绑定**，添加或编辑类型为 **https** 的绑定。
5. 在 **SSL 证书**中选择刚导入的证书。

如果密码正确，Windows 仍然拒绝导入 PFX，请打开**兼容模式**重新导出。

### 检查结果

```bash
openssl s_client -connect www.example.com:443 -servername www.example.com \
  -verify_hostname www.example.com -CAfile example-root-ca.pem </dev/null
```

输出中应有 `Verify return code: 0 (ok)`，`Certificate chain` 部分应列出证书和签发 CA。出现 `unable to get local issuer certificate` 或 `unable to verify the first certificate`，通常是因为服务器只发送了自己的证书，请改用**完整链**。

## 信任根 CA

只安装根证书，绝不要分发私钥。信任根证书的设备会接受它下面签发的所有证书，所以要通过不会被他人替换文件的渠道分发，并核对指纹：

```bash
openssl x509 -in example-root-ca.pem -noout -fingerprint -sha256
```

在 CertVault 中打开 **CA 证书**，进入**详情**、**X.509 详情**，**指纹**一栏显示的应是同一个值。

所有 CA 证书也可以不登录直接下载，格式为 DER：

```bash
curl -fo example-root-ca.der https://certvault.example.com/pki/ca/<UUID>.crt
openssl x509 -inform der -in example-root-ca.der -out example-root-ca.pem
```

### Windows

以管理员身份打开命令提示符，为这台电脑的所有用户安装：

```bat
certutil -addstore -f Root example-root-ca.crt
```

没有管理员权限时，可以只为自己的账户安装：`certutil -user -addstore Root example-root-ca.crt`。在域环境中，可以通过组策略的**公钥策略**、**受信任的根证书颁发机构**统一分发。

### macOS

```bash
sudo security add-trusted-cert -d -r trustRoot \
  -k /Library/Keychains/System.keychain example-root-ca.pem
```

也可以使用导出窗口中的描述文件：

1. 点击**下载 .mobileconfig**，双击下载的文件。
2. 在**系统设置 > 通用 > 设备管理**中确认安装，旧版在**隐私与安全性 > 描述文件**。
3. 如果浏览器仍有警告，打开“钥匙串访问”，把根证书设为**始终信任**。

### iPhone 与 iPad

1. 在电脑上打开该 CA 的导出窗口，或由它签发的 SSL 证书的导出窗口。
2. 用相机扫描二维码，在 Safari 中打开链接，允许下载。
3. 打开**设置**，点按**已下载描述文件**并安装。
4. 进入**设置 > 通用 > 关于本机 > 证书信任设置**，为根证书开启完全信任。跳过这一步，Safari 仍会显示警告。

设备需要能访问 CertVault 服务器。描述文件会安装该 CA 及其上面的各级 CA。文件没有签名，显示**未验证**属于正常现象。Apple 设备不支持 Ed25519，因此 Ed25519 的 CA 没有描述文件。

### Android

不同厂商和版本的菜单名称会有差别。

1. 把 `example-root-ca.crt` 复制到设备。
2. 打开设置，搜索 **CA 证书**。通常位于**安全**、**加密与凭据**、**安装证书**。
3. 确认警告并选择文件。

从 Android 7 开始，应用默认不信任用户安装的证书，除非开发者允许。所以可能出现浏览器能打开、应用却报错的情况。

### Debian 与 Ubuntu

文件必须是 PEM 格式，扩展名必须是 `.crt`，其他文件会被忽略。

```bash
sudo cp example-root-ca.pem /usr/local/share/ca-certificates/example-root-ca.crt
sudo update-ca-certificates
```

要移除时，删除该文件并执行 `sudo update-ca-certificates --fresh`。

### RHEL、Rocky Linux、AlmaLinux、Fedora

```bash
sudo cp example-root-ca.pem /etc/pki/ca-trust/source/anchors/example-root-ca.crt
sudo update-ca-trust
```

要移除时，删除该文件并再次执行 `sudo update-ca-trust`。

### Firefox

Firefox 有自己的证书库。

1. 打开**设置**、**隐私与安全**，在证书部分点击**查看证书**。
2. 在**证书颁发机构**标签页点击**导入**，选择根证书。
3. 勾选信任此 CA 来标识网站。

### Java

Java 默认不使用操作系统的证书库。请导入到应用实际使用的那个 Java 中。`changeit` 是默认密码。

```bash
sudo keytool -importcert -cacerts -storepass changeit -noprompt \
  -alias example-root-ca -file example-root-ca.pem
```

完成后重启应用。要移除时执行 `keytool -delete -cacerts -alias example-root-ca`。升级 Java 可能会替换证书库，如果之后发现证书不见了，需要重新导入。

### 在 Dockerfile 中

容器不会使用宿主机的证书，需要在构建镜像时加入根证书。

Debian 与 Ubuntu：

```dockerfile
FROM debian:13-slim
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates \
    && rm -rf /var/lib/apt/lists/*
COPY example-root-ca.pem /usr/local/share/ca-certificates/example-root-ca.crt
RUN update-ca-certificates
```

Alpine：

```dockerfile
FROM alpine
COPY example-root-ca.pem /usr/local/share/ca-certificates/example-root-ca.crt
RUN apk add --no-cache ca-certificates && update-ca-certificates
```

Java：

```dockerfile
FROM eclipse-temurin:25-jre
COPY example-root-ca.pem /tmp/example-root-ca.pem
RUN keytool -importcert -cacerts -storepass changeit -noprompt \
    -alias example-root-ca -file /tmp/example-root-ca.pem
```

## 常见问题

| 现象 | 可能的原因 |
| --- | --- |
| 浏览器提示颁发者未知 | 这台设备没有安装根证书，或服务器没有发送签发 CA |
| 浏览器提示名称不匹配 | 主体备用名称中缺少该主机名。需要重新申请证书，续期不能添加名称 |
| 浏览器正常，但 Java、Firefox 或容器报错 | 它们使用各自的证书库 |
| PFX 无法导入 | 软件较旧，打开**兼容模式**重新导出 |
| 服务器无法启动，提示密钥不匹配 | 私钥和证书不是一对，用上面的命令核对 |
