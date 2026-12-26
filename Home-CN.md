# CertVault

[English](Home)

CertVault 是一个自托管的私有证书颁发平台。管理员创建或导入 CA，并决定谁可以使用；用户在网页上、通过 API 或 AI 客户端申请、续期和导出 SSL 证书。

本文档适用于 3.11.1 版本。

![仪表盘，包含信任星图和到期跑道](images/dash-overview.zh.png)

## 从哪里开始

| 你想做什么 | 阅读 |
|---|---|
| 从登录开始，得到第一张可用、受信任的证书 | [快速入门](Quick-Start-CN) |
| 了解 CA、证书链、绑定和角色 | [基本概念](Concepts-CN) |
| 安装 CertVault | [Docker](Deployment-Docker-CN) 或 [Kubernetes](Deployment-Kubernetes-CN) |
| 解决问题 | [故障排查](Troubleshooting-CN) |

## 整体关系

```mermaid
flowchart LR
  A["管理员"] -->|"创建或导入"| CA["CA"]
  A -->|"绑定用户"| CA
  U["用户"] -->|"申请证书"| CA
  CA -->|"签发"| C["SSL 证书"]
  C -->|"导出并安装"| S["服务器或设备"]
  API["API、AI 客户端"] -->|"申请证书"| CA
```

## 使用证书

- [仪表盘](Dashboard-CN)：查看哪些证书即将到期，以及 CA 与证书的关系
- [SSL 证书](SSL-Certificates-CN)：申请、查看、续期和删除
- [导出与安装](Export-and-Install-CN)：文件格式、Web 服务器配置，以及在设备上信任根 CA
- [证书工具](Certificate-Tools-CN)：解析和转换任意证书、证书链、私钥或 PFX 文件
- [登录与通行密钥](Sign-In-and-Passkeys-CN)、[我的账户](My-Account-CN)

## 管理 CA

- [CA 证书](CA-Certificates-CN)：创建、导入、续期和停用 CA
- [CA 绑定](CA-Binding-CN)：决定谁可以用某个 CA 签发证书
- [吊销](Revocation-CN)：吊销证书并发布吊销列表
- [交叉签发](Cross-Signing-CN)：更换根证书，同时不影响现有设备

## 系统管理

- [用户](Users-CN)、[会话与令牌](Sessions-and-Tokens-CN)、[审计日志](Audit-Log-CN)
- [系统设置](System-Settings-CN)、[第三方登录](OIDC-Providers-CN)

## 自动化

- [API 令牌](API-Tokens-CN)、[REST API](REST-API-CN)、[命令行](CLI-CN)
- [AI 客户端（MCP）](MCP-CN)、[应用授权](Applications-CN)

## 部署与运维

- [Docker](Deployment-Docker-CN)、[Kubernetes](Deployment-Kubernetes-CN)、[反向代理](Reverse-Proxy-CN)
- [配置参考](Configuration-CN)
- [备份与升级](Backup-and-Upgrade-CN)、[监控](Monitoring-CN)、[故障排查](Troubleshooting-CN)

截图来自演示环境，其中的数据均为虚构。
