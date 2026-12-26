# 快速开始

[English](Quick-Start)

本页带你在已运行的 CertVault 上，从空的 CA 列表开始，做到服务器用上证书。创建 CA 和绑定用户需要管理员角色，申请和导出证书普通用户即可完成，根证书则要在每台设备上安装。

示例会创建一个根 CA、一个下级签发 CA，以及 `www.example.com` 的证书。还没有安装 CertVault 的话，先看 [Docker 部署](Deployment-Docker-CN)或 [Kubernetes 部署](Deployment-Kubernetes-CN)。术语解释见[基本概念](Concepts-CN)。

## 登录

1. 打开 CertVault 服务器的地址。
2. 输入用户名或邮箱以及密码，点击**登录**。账户已添加通行密钥时，也可以点击**使用通行密钥登录**。

![登录页，有用户名、密码和通行密钥按钮](images/start-sign-in.zh.png)

## 创建根 CA

设备最终信任的是根 CA，所以有效期要设得长一些。它的密钥算法会被所有下级沿用，之后不能更改。Apple 设备不支持 Ed25519，如果要在 iPhone、iPad 或 Mac 上使用，请选择 EC 或 RSA。

1. 在侧边栏打开 **CA 证书**，点击**申请证书**。
2. **签发 CA** 留空，这样创建的就是自签名的根 CA。
3. 选择**算法**（例如 **EC**）和**密钥长度**（例如 384）。
4. 填写主体信息。**国家**是两个大写字母的代码。
5. 设置**有效期**，例如 **3650 天**。
6. 填写**备注**，各个列表都用它作为名称。
7. 点击**申请**。

![填写好的根 CA 申请窗口](images/start-root-ca.zh.png)

## 创建签发 CA

1. 再次点击**申请证书**。
2. 在**签发 CA** 中选择刚创建的根 CA，算法随之固定为根 CA 的算法。
3. 保持**允许子 CA** 关闭，这个 CA 只需要签发 SSL 证书。
4. 填写主体信息，通用名称要与根 CA 不同。有效期设得比根 CA 短，例如 **1825 天**；下级 CA 的到期时间不能晚于上级。
5. 填写**备注**，点击**申请**。

![填写好的下级签发 CA 申请窗口](images/start-issuing-ca.zh.png)

这两步的详细说明见 [CA 证书](CA-Certificates-CN)。

## 绑定用户

用户只能用已绑定的 CA 申请证书。账户需要事先存在，由超级管理员在[用户管理](Users-CN)中创建。

1. 在侧边栏打开 **CA 绑定**。
2. 在左侧选择签发 CA。
3. 切换到**未绑定**，搜索用户。
4. 点击**绑定**。

![CA 绑定页，显示一位尚未绑定的用户](images/start-binding.zh.png)

你自己创建的 CA 已经绑定了你。如果证书由你自己申请，可以跳过这一步。详见 [CA 绑定](CA-Binding-CN)。

## 申请证书

以该用户的身份登录后：

1. 打开 **SSL 证书**，点击**申请证书**。
2. 选择**签发 CA**。
3. 填写主体信息，**通用名称 (CN)** 填主机名。
4. 设置**有效期**，最长 365 天。
5. 在**主体备用名称 (SAN)** 下点击**添加名称**，再填一次主机名。访问该服务时用到的其他域名和 IP 地址也都要加上。浏览器只核对这里的名称，不看通用名称。
6. 填写**备注**，点击**申请**。

![为 www.example.com 填写好的申请窗口](images/start-request.zh.png)

详见 [SSL 证书](SSL-Certificates-CN)。

## 导出证书和私钥

1. 在列表中找到这张证书，点击该行的**导出**。
2. 点击**完整链**（图中 1）。文件里包含你的证书和签发 CA。
3. 输入**账户密码**（图中 2），点击**导出私钥**。
4. 把两个文件复制到服务器，并写入服务器的配置。

![导出窗口，标出了“完整链”和密码输入框](images/start-export.zh.png)

以 nginx 为例：

```nginx
ssl_certificate     /etc/nginx/ssl/www.example.com.pem;
ssl_certificate_key /etc/nginx/ssl/www.example.com.key;
```

私钥要妥善保管，不要通过邮件或聊天工具发送。其他服务器和格式见[导出与安装](Export-and-Install-CN)。

## 在设备上安装根证书

设备信任根证书之前，访问这个网站会出现警告。

1. 由根 CA 的所有者打开 **CA 证书**，点击根 CA 所在行的**导出**。
2. 对于电脑和服务器，点击**证书**，把下载的 `.pem` 文件发给使用者。文件里没有机密内容。
3. 对于 iPhone 或 iPad，用相机扫描二维码，按窗口中的三个步骤操作。

![根 CA 的导出窗口，包含供 Apple 设备使用的二维码](images/start-export-root.zh.png)

例如在 Debian 或 Ubuntu 上：

```bash
sudo cp example-root-ca.pem /usr/local/share/ca-certificates/example-root-ca.crt
sudo update-ca-certificates
```

Windows、macOS、Android、其他 Linux 发行版、Firefox、Java 和容器的做法见[导出与安装](Export-and-Install-CN)。

完成后在设备上打开 `https://www.example.com`，浏览器不再显示警告。
