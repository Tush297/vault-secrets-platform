# 01 · Architecture

## Node layout

Four Ubuntu VMs, each with a clear role. Every client talks to one **floating virtual IP (VIP)**, never to an individual node.

| Node | Role |
|---|---|
| `security-01` | HAProxy (primary), Keepalived MASTER, Vault active leader, etcd member |
| `security-02` | HAProxy (backup), Keepalived BACKUP, Vault standby, etcd member |
| `db-01` | PostgreSQL (Patroni leader), Vault standby, etcd member |
| `app-01` | Keycloak + Vaultwarden (Docker), PostgreSQL replica |
| **VIP** | Floating address shared by the HAProxy pair; moves on failover |

```mermaid
flowchart LR
    C[Clients] --> VIP((Floating VIP))
    VIP --> S1[security-01<br/>HAProxy MASTER<br/>Vault leader]
    VIP -.failover.-> S2[security-02<br/>HAProxy BACKUP<br/>Vault standby]
    S1 --> DB[db-01<br/>Patroni leader<br/>Vault standby]
    S1 --> APP[app-01<br/>Keycloak + Vaultwarden<br/>PG replica]
    S2 --> DB
    S2 --> APP
```

## Network model

- **Private network only.** No service is internet-facing. This is intentional: the attack surface for a secrets platform should be as small as possible.
- **Internal DNS names** all resolve to the VIP, so clients never hard-code a node:

  ```
  <VIP>   vault.internal  keycloak.internal  bitwarden.internal  pg.internal
  ```

- **HAProxy** routes each service to the right backend:
  - Vault: health-checked against `/v1/sys/health`, so traffic goes to the active node
  - Keycloak: HTTP to `app-01`
  - Vaultwarden: TCP passthrough (TLS terminated at the app)
  - PostgreSQL: leader-aware routing using Patroni's REST health endpoint

## Service responsibilities

| Service | Holds | Who uses it |
|---|---|---|
| Vault | Application / machine secrets (API keys, DB creds, tokens) | Apps (AppRole), engineers (OIDC via Keycloak) |
| Vaultwarden | Human / shared passwords (dashboards, vendor portals) | Team members via browser extension or web vault |
| Keycloak | Identities, groups, MFA, sessions | Everyone; source of truth for "who is allowed" |
| PostgreSQL | Keycloak and Vaultwarden state | Services only |

## Why this split?

**Vault vs Vaultwarden.** Machines and humans have different needs. Apps need an API, short-lived tokens and audit trails. Humans need a browser extension and autofill. One tool doing both badly is worse than two tools each doing one job well.

**Keycloak in front of Vault.** Engineers log in with SSO and MFA, so there are no separate Vault passwords to manage, rotate or leak. Disabling someone in Keycloak cuts their access everywhere.
