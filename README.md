# Enterprise Secret-Management Platform

A self-hosted, highly available platform that stops secrets from leaking through source code and chat. Built end to end on four Ubuntu VMs using HashiCorp Vault, Keycloak, Vaultwarden, HAProxy/Keepalived and PostgreSQL/Patroni.

> **Note:** This repo documents the design and implementation. All hostnames, IP addresses, realm names, ports and identifiers are **generic placeholders**. No real credentials, keys, tokens or internal network details are included.

---

## The problem

Two common failure modes cause most secret leaks in engineering teams:

1. **Secrets in code.** API keys hardcoded in application code or config files end up committed to version control. Public repos are scanned by automated bots within minutes of a push.
2. **Secrets in chat.** Keys and passwords shared over team chat sit in message history indefinitely: no expiry, no audit trail, no revocation.

The goal was to make both **structurally impossible**, not just "be more careful".

## The solution at a glance

| Problem | Fix | Tool |
|---|---|---|
| Secrets hardcoded in apps | Apps fetch secrets at runtime using a machine identity | Vault + AppRole |
| Keys pasted in chat | Single-use, short-TTL wrapped tokens | Vault response wrapping |
| Shared human passwords | Team password vault with org/collection sharing | Vaultwarden |
| Who can access what | Central SSO, mandatory MFA, group-based RBAC | Keycloak + OIDC |
| Leavers keep access | One-click disable revokes sessions everywhere | Keycloak |
| "Who read that secret?" | Every access logged, values HMAC-hashed | Vault audit device |
| Single points of failure | 3-node Raft, floating VIP, DB auto-failover | HAProxy, Keepalived, Patroni |

## Architecture

```mermaid
flowchart TD
    U[Team member] --> KC[Keycloak<br/>SSO + mandatory MFA + group check]
    KC -->|OIDC, authorised group only| V[Vault HA cluster<br/>application secrets]
    U --> VW[Vaultwarden<br/>human / shared passwords]
    APP[Application server] -->|AppRole machine identity| V
    V --> AUD[Audit log<br/>values HMAC-hashed]
    subgraph HA[High-availability layer]
        LB[HAProxy + Keepalived<br/>floating VIP]
    end
    LB -.fronts.-> V
    LB -.fronts.-> KC
    LB -.fronts.-> VW
```

Full details: [docs/01-architecture.md](docs/01-architecture.md)

## Documentation

| # | Doc | What it covers |
|---|---|---|
| 01 | [Architecture](docs/01-architecture.md) | Node layout, network model, service routing |
| 02 | [Vault](docs/02-vault.md) | Raft cluster, KV v2, policies, audit, response wrapping |
| 03 | [Keycloak + OIDC](docs/03-keycloak-oidc.md) | Realm, MFA, RBAC, Vault SSO, group-claim gating |
| 04 | [Vaultwarden](docs/04-vaultwarden.md) | Team password manager setup |
| 05 | [AppRole secret injection](docs/05-approle-secret-injection.md) | Apps fetching secrets at boot, proven through reboot |
| 06 | [High availability & operations](docs/06-ha-and-operations.md) | HAProxy/Keepalived, Patroni/etcd, backups, health checks |
| 07 | [Lessons learned](docs/07-lessons-learned.md) | Gotchas and how they were fixed |
| 08 | [Cloud migration automation](docs/08-cloud-migration-automation.md) | Ansible, Terraform, monitoring and tracker automation work |
| 09 | [Limitations & roadmap](docs/09-limitations-and-roadmap.md) | Known gaps and what comes next |

## Tech stack

| Area | Tools |
|---|---|
| Secrets | HashiCorp Vault (Raft, KV v2, AppRole, OIDC, response wrapping) |
| Identity | Keycloak (OIDC provider, TOTP MFA, RBAC) |
| Passwords | Vaultwarden (Bitwarden-compatible) |
| HA / LB | HAProxy, Keepalived (VRRP floating VIP) |
| Database | PostgreSQL, Patroni, etcd |
| Runtime | Docker, systemd |
| Automation | Ansible, Terraform, Bash, curl + jq |
| Cloud | IBM Cloud (Classic, VPC, Cloud Monitoring) |
| OS | Ubuntu Server |

## Working principles

- **No checkbox without proof.** Every component was verified with real command output: failover tests, reboot tests, negative (permission-denied) tests, audit-log confirmation.
- **Least privilege by default.** Each application gets a policy scoped to exactly one secret path.
- **Secrets never at rest in plaintext.** Fetched at startup into tmpfs and never baked into images or config files.
- **Built to be handed over.** Runbooks, a team user guide and deferred-item docs were written so the platform runs without its builder.

## Author

**Tushar** · Linux Administrator · RHCSA · RHCE
GitHub: [@Tush297](https://github.com/Tush297)
