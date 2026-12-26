# CertVault CLI

[中文](CLI-CN)

CertVault CLI (`cv`) is a separate command-line tool for CertVault, in the repository [gregPerlinLi/CertVaultCLI](https://github.com/gregPerlinLi/CertVaultCLI). This page says what its current version can do and whether you can use it with your server.

> **Note:** The current CLI, version 2.0.0, cannot sign in to CertVault 3.11.1. Use the [REST API](REST-API) with an [API token](API-Tokens) for scripts until a compatible version is available.

## Compatibility

Checked in December 2026 with the CLI built from the `main` branch (last change in February 2026) against a CertVault 3.11.1 server:

| Function | With server 3.11.1 |
|---|---|
| Set the server address, help, shell completion | Works |
| `cv login` with username and password | Fails: `login succeeded but no session cookie received` |
| All commands that read or change data | Fail: `Authentication required. (code 401)` |
| API tokens (`cvt_…`) | Not supported; there is no option, setting or variable for a token |
| Signing in through the browser or with a device code (OAuth) | Not supported by the CLI |

The reason is the way of signing in. The CLI expects the session cookie `JSESSIONID`. Since version 3.0.0, the server answers a sign-in with an access token instead, which this CLI does not understand.

Two side effects of trying anyway:

- The server accepts the password before the CLI gives up. Every failed `cv login` therefore leaves a session of `CertVaultCLI` in your account. You can end it under **My account → Security**; see [My account](My-Account).
- `cv logout` reports success even when you were never signed in.

The server is already prepared for a newer CLI: it knows the application `CertVault CLI` and offers the browser and device code sign-in for it. The page **Connect a device** in the web UI belongs to that. See [Applications](Applications).

Servers older than 3.0.0 used the session cookie. The CLI was not tested with them for this page.

There is also a terminal interface by the same author, [CertVaultCLIX](https://github.com/gregPerlinLi/CertVaultCLIX) (`cvx`). According to its source code, its version 1.0.2 uses the same cookie, so the same limit is to be expected. It was not tried.

## Install

The repository has no releases with finished programs. You need Go 1.24 or later to build it:

```bash
git clone https://github.com/gregPerlinLi/CertVaultCLI.git
cd CertVaultCLI
make build
./cv --help
```

`go install github.com/gregPerlinLi/CertVaultCLI@latest` also works, but names the program `CertVaultCLI` instead of `cv`.

## Set the server

```bash
cv config set-url https://certvault.example.com
cv config get-url
```

Without this, the CLI uses `http://127.0.0.1:1888`. The address and the session are stored in `~/.certvault/config.json`.

## Commands

These are the commands of version 2.0.0. All of them except `config`, `completion` and `help` need a sign-in and therefore do not work with server 3.11.1.

| Command | Purpose |
|---|---|
| `cv login`, `cv logout` | Sign in and out |
| `cv profile`, `cv profile update` | Show or change your profile and password |
| `cv session list`, `logout`, `logout-all` | Your sign-in sessions |
| `cv ca list`, `get`, `get-cert` | CAs bound to you and their certificates |
| `cv cert list`, `get`, `get-cert`, `get-privkey` | Your SSL certificates and private keys |
| `cv cert issue`, `renew`, `delete`, `update-comment` | Issue and manage SSL certificates |
| `cv admin users` | List users |
| `cv admin ca …` | Create, import, renew, delete, enable and bind CAs |
| `cv superadmin …` | Users, roles, sessions and counts |

`cv <command> --help` shows the options. The README of the repository differs from the program in two places:

- It lists `cv admin cert issue`, `renew` and `delete`. The commands are `cv cert issue`, `cv cert renew` and `cv cert delete`.
- It uses `--not-after` with a date. The option is `--expiry` with a number of days.

The CLI has no commands for revoking certificates, cross-signing, passkeys, API tokens or the audit log.

## What to use instead

| Task | Use |
|---|---|
| Scripts and CI jobs | [REST API](REST-API) with an [API token](API-Tokens); that page has a ready renewal script |
| Asking and issuing in plain language from a terminal | An AI client connected through [MCP](MCP) |
| Single tasks | The web UI |
