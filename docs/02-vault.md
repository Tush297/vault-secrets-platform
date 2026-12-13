# 02 · HashiCorp Vault

Vault is the core of the leak fix: application secrets live here and nowhere else.

## Cluster

| Setting | Value |
|---|---|
| Nodes | 3 (one active leader, two standbys) |
| Storage | Integrated Raft |
| Unseal | Shamir secret sharing, **3-of-5** threshold, shares held by different people |
| Quorum | Survives the loss of any one node |

Health check across the cluster:

```bash
export VAULT_ADDR='http://127.0.0.1:8200'
vault operator raft list-peers
vault status
```

## Secrets engine: KV v2

- **Versioned.** Old values can be recovered after an accidental overwrite.
- **Soft delete.** Metadata stays for forensics even after a secret is deleted.
- **Path convention.** One obvious home per codebase:

  ```
  secret/projects/<repo-name>/<secret-name>
  # e.g. secret/projects/customer-portal/api-key
  ```

## Policies (least privilege)

| Policy | Access |
|---|---|
| `it-viewer` | `read`, `list` on `secret/projects/*` |
| `it-admin-projects` | Full CRUD on `secret/projects/*` |
| `<app>-read` | `read` on **one** specific path only (one policy per application) |

Example per-app policy:

```hcl
path "secret/data/projects/<app>/<secret-name>" {
  capabilities = ["read"]
}
```

## Audit logging

- File audit device enabled: every read, write, wrap and unwrap is recorded.
- Secret values in the log are **HMAC-SHA256 hashed**, so the log can be reviewed without exposing secrets.
- The log is root-readable only.

```bash
vault audit enable file file_path=/var/log/vault/audit.log
```

## Response wrapping: replacing "paste it in chat"

Instead of pasting a key into team chat, the sender wraps it into a **single-use token with a short TTL**:

```bash
# Sender
vault kv get -wrap-ttl=15m secret/projects/<repo>/<name>
# -> returns a wrapping token; send THAT, not the secret

# Recipient (once)
vault unwrap <wrapping-token>
```

| Property | Effect |
|---|---|
| Single use | A second unwrap fails, so an old chat message holding the token is worthless |
| Short TTL | An unused token expires on its own |
| Tamper evident | If the recipient's unwrap fails, someone else got there first, so rotate |
| Audited | Both wrap and unwrap appear in the audit log |

Validated both via CLI and **entirely through the web UI** (no terminal), so non-CLI teammates can use it.

## Verified behaviour

- [x] Store / read / delete / version rollback
- [x] Response wrapping: single use, expiry, second unwrap rejected
- [x] Token revoke
- [x] Leader failover with standbys taking over
- [x] Audit entries for every operation
