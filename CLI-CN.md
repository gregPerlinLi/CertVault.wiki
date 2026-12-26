# CertVault CLI

[English](CLI)

CertVault CLI（`cv`）是 CertVault 的命令行工具，单独维护在仓库 [gregPerlinLi/CertVaultCLI](https://github.com/gregPerlinLi/CertVaultCLI) 中。本页说明它当前版本的功能，以及能否用于你的服务器。

> **注意：** CLI 当前版本为 2.0.0，无法登录 CertVault 3.11.1。在兼容的版本发布之前，脚本请使用 [REST API](REST-API-CN) 和 [API 令牌](API-Tokens-CN)。

## 兼容性

以下结果来自 2026 年 12 月的测试：CLI 由 `main` 分支构建（最后更新于 2026 年 2 月），服务器版本为 CertVault 3.11.1。

| 功能 | 在 3.11.1 服务器上 |
|---|---|
| 设置服务器地址、查看帮助、Shell 补全 | 可用 |
| 用 `cv login` 通过用户名和密码登录 | 失败：`login succeeded but no session cookie received` |
| 所有读取或修改数据的命令 | 失败：`Authentication required. (code 401)` |
| API 令牌（`cvt_…`） | 不支持，没有可以填写令牌的选项、配置或环境变量 |
| 通过浏览器或设备代码登录（OAuth） | CLI 不支持 |

原因在于登录方式。CLI 需要名为 `JSESSIONID` 的会话 Cookie，而服务器从 3.0.0 起改为在登录后返回访问令牌，这个版本的 CLI 无法识别。

如果仍然尝试登录，会有两个副作用：

- CLI 报错之前，服务器已经接受了密码。因此每次失败的 `cv login` 都会在你的账户中留下一个 `CertVaultCLI` 会话，可以在**我的账户 → 安全**中结束它，见[我的账户](My-Account-CN)。
- 即使从未登录成功，`cv logout` 也会显示成功。

服务器已经为新版 CLI 做好准备：它内置了 `CertVault CLI` 这个应用，并支持浏览器登录和设备代码登录。网页上的**连接设备**页面就是为此提供的，见[应用授权](Applications-CN)。

3.0.0 之前的服务器使用会话 Cookie。本页没有测试 CLI 与这些版本的配合情况。

同一作者还有一个终端界面工具 [CertVaultCLIX](https://github.com/gregPerlinLi/CertVaultCLIX)（`cvx`）。从源代码看，它的 1.0.2 版本使用同样的 Cookie，应当有同样的限制，但没有实际测试。

## 安装

仓库没有发布编译好的程序，需要用 Go 1.24 或更高版本自行构建：

```bash
git clone https://github.com/gregPerlinLi/CertVaultCLI.git
cd CertVaultCLI
make build
./cv --help
```

也可以运行 `go install github.com/gregPerlinLi/CertVaultCLI@latest`，但得到的程序名是 `CertVaultCLI`，不是 `cv`。

## 设置服务器地址

```bash
cv config set-url https://certvault.example.com
cv config get-url
```

不设置时，默认使用 `http://127.0.0.1:1888`。地址和会话保存在 `~/.certvault/config.json` 中。

## 命令

下表是 2.0.0 版本的命令。除 `config`、`completion` 和 `help` 外都需要登录，因此在 3.11.1 服务器上无法使用。

| 命令 | 用途 |
|---|---|
| `cv login`、`cv logout` | 登录和登出 |
| `cv profile`、`cv profile update` | 查看或修改个人资料和密码 |
| `cv session list`、`logout`、`logout-all` | 管理自己的登录会话 |
| `cv ca list`、`get`、`get-cert` | 查看绑定给你的 CA 及其证书 |
| `cv cert list`、`get`、`get-cert`、`get-privkey` | 查看自己的 SSL 证书和私钥 |
| `cv cert issue`、`renew`、`delete`、`update-comment` | 签发和管理 SSL 证书 |
| `cv admin users` | 列出用户 |
| `cv admin ca …` | 创建、导入、续期、删除、启停和绑定 CA |
| `cv superadmin …` | 管理用户、角色和会话，查看数量统计 |

用 `cv <命令> --help` 查看选项。仓库 README 与程序有两处不一致：

- README 中写的是 `cv admin cert issue`、`renew` 和 `delete`，实际命令是 `cv cert issue`、`cv cert renew` 和 `cv cert delete`。
- README 用 `--not-after` 指定日期，实际选项是 `--expiry`，值为天数。

CLI 没有吊销证书、交叉签发、通行密钥、API 令牌和审计日志相关的命令。

## 替代方式

| 任务 | 使用 |
|---|---|
| 脚本和 CI 任务 | [REST API](REST-API-CN) 加 [API 令牌](API-Tokens-CN)，其中有现成的续期脚本 |
| 在终端中用自然语言查询和签发 | 通过 [MCP](MCP-CN) 连接的 AI 客户端 |
| 单次操作 | 网页界面 |
