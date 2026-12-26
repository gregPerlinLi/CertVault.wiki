# CertVault

[中文](Home-CN)

CertVault is a self-hosted platform for running your own certificate authority. Administrators create or import CAs and decide who may use them; users request, renew and export SSL certificates in the browser, over the API, or through an AI client.

This documentation describes version 3.11.1.

![The dashboard with the trust constellation and the expiry runway](images/dash-overview.en.png)

## Where to start

| You want to | Read |
|---|---|
| Get a first certificate working, from sign-in to a trusted website | [Quick start](Quick-Start) |
| Understand CAs, chains, bindings and roles | [Concepts](Concepts) |
| Install CertVault | [Docker](Deployment-Docker) or [Kubernetes](Deployment-Kubernetes) |
| Solve a problem | [Troubleshooting](Troubleshooting) |

## How it fits together

```mermaid
flowchart LR
  A["Administrator"] -->|"creates or imports"| CA["CA"]
  A -->|"binds users to"| CA
  U["User"] -->|"requests from"| CA
  CA -->|"issues"| C["SSL certificate"]
  C -->|"exported to"| S["Server or device"]
  API["API, MCP client"] -->|"requests from"| CA
```

## Using certificates

- [Dashboard](Dashboard): what expires soon, and how CAs and certificates are related
- [SSL certificates](SSL-Certificates): request, inspect, renew and delete
- [Export and install](Export-and-Install): file formats, web servers, and trusting your root CA on devices
- [Certificate tools](Certificate-Tools): decode and convert any certificate, chain, key or PFX file
- [Sign-in and passkeys](Sign-In-and-Passkeys) and [My account](My-Account)

## Running a CA

- [CA certificates](CA-Certificates): create, import, renew and disable CAs
- [CA binding](CA-Binding): decide who may issue from a CA
- [Revocation](Revocation): revoke certificates and publish revocation lists
- [Cross-signing](Cross-Signing): replace a root without breaking existing devices

## Administration

- [Users](Users), [Sessions and tokens](Sessions-and-Tokens), [Audit log](Audit-Log)
- [System settings](System-Settings) and [Sign-in providers](OIDC-Providers)

## Automation

- [API tokens](API-Tokens), [REST API](REST-API), [Command line](CLI)
- [AI clients (MCP)](MCP) and [Applications](Applications)

## Operations

- [Docker](Deployment-Docker), [Kubernetes](Deployment-Kubernetes), [Reverse proxy](Reverse-Proxy)
- [Configuration reference](Configuration)
- [Backup and upgrade](Backup-and-Upgrade), [Monitoring](Monitoring), [Troubleshooting](Troubleshooting)

The screenshots show a demo installation with fictional data.
