# 05 · AppRole Secret Injection

This is the actual fix for "secrets in code". An application proves its identity to Vault with **AppRole**, fetches only the one secret it needs at startup, and never stores it on disk.

## Pilot

The pilot target was Vaultwarden's admin token on `app-01`.

**Discovery.** No admin token existed anywhere (neither env vars nor `config.json`), so the admin panel had been silently disabled since first deployment. The pilot became "build it correctly from scratch" rather than "migrate".

## Flow

```mermaid
sequenceDiagram
    participant S as systemd (app-01)
    participant V as Vault (via VIP)
    participant C as Container
    S->>V: AppRole login (role_id + wrapped secret_id)
    V-->>S: Short-lived client token
    S->>V: Read secret/projects/<app>/<name>
    V-->>S: Secret value
    S->>S: Render config into /run (tmpfs) with jq
    S->>C: Start container with env file
    Note over V: Every step recorded in audit log
```

## Setup (Vault side)

```bash
vault auth enable approle

# One policy, one path, read only
vault policy write <app>-read - <<EOF
path "secret/data/projects/<app>/<secret-name>" {
  capabilities = ["read"]
}
EOF

vault write auth/approle/role/<app> \
    token_policies="<app>-read" \
    token_ttl=10m token_max_ttl=30m \
    secret_id_bound_cidrs="<haproxy-node-1>/32,<haproxy-node-2>/32" \
    token_bound_cidrs="<haproxy-node-1>/32,<haproxy-node-2>/32"
```

> **Why the HAProxy IPs and not the app's IP?** See the CIDR gotcha in [07 · Lessons learned](07-lessons-learned.md).

## Fetch script (app side, no Vault CLI installed)

The Vault binary is deliberately **not** installed on app nodes. Everything uses `curl` + `jq` against the HTTP API.

```bash
#!/usr/bin/env bash
# /usr/local/bin/fetch-app-secret.sh  (illustrative, placeholders only)
set -euo pipefail

VAULT_ADDR="https://vault.internal"
ROLE_ID_FILE="/etc/<app>/role_id"          # not secret on its own
SECRET_ID_FILE="/etc/<app>/secret_id"      # root-only, 0400
OUT="/run/<app>/env"                       # tmpfs: gone on reboot

ROLE_ID=$(cat "$ROLE_ID_FILE")
SECRET_ID=$(cat "$SECRET_ID_FILE")

TOKEN=$(curl -sf --request POST \
  --data "$(jq -n --arg r "$ROLE_ID" --arg s "$SECRET_ID" '{role_id:$r, secret_id:$s}')" \
  "$VAULT_ADDR/v1/auth/approle/login" | jq -r '.auth.client_token')

VALUE=$(curl -sf -H "X-Vault-Token: $TOKEN" \
  "$VAULT_ADDR/v1/secret/data/projects/<app>/<secret-name>" | jq -r '.data.data.value')

install -d -m 0700 "$(dirname "$OUT")"
umask 077
printf 'ADMIN_TOKEN=%s\n' "$VALUE" > "$OUT"

# Revoke our own token; it's no longer needed
curl -sf -X POST -H "X-Vault-Token: $TOKEN" "$VAULT_ADDR/v1/auth/token/revoke-self" >/dev/null
```

## systemd unit

```ini
# /etc/systemd/system/<app>.service  (illustrative)
[Unit]
Description=<app> container with secrets fetched from Vault
After=network-online.target docker.service
Wants=network-online.target
Requires=docker.service

[Service]
ExecStartPre=-/usr/bin/docker rm -f <app>
ExecStartPre=/usr/local/bin/fetch-app-secret.sh
ExecStart=/usr/bin/docker run --name <app> --env-file /run/<app>/env <image>
ExecStop=/usr/bin/docker stop <app>
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

## Secret-ID delivery with response wrapping

The `secret_id` is never shown on screen. It's generated **wrapped**, and only the single-use wrapping token is handed to the host, which unwraps it once:

```bash
# On a Vault admin node
vault write -wrap-ttl=5m -f auth/approle/role/<app>/secret-id
# -> wrapping token (single use)

# On the app host
curl -sf -X POST -H "X-Vault-Token: <wrapping-token>" \
  https://vault.internal/v1/sys/wrapping/unwrap | jq -r '.data.secret_id'
```

## Proof

| Test | Result |
|---|---|
| Full host reboot of `app-01`, no human input | Container came up with a fresh secret |
| Vault audit log after reboot | Fresh AppRole login + read recorded |
| Negative test: read any other path with the app token | `permission denied` |
| Secret on disk | Only in `/run` (tmpfs), never in the image or config files |

## Patterns for real applications

| Pattern | When to use |
|---|---|
| **Env-var injection** (above) | App reads config from environment |
| **JSON config template + jq** | App needs a config file: render into `/run` at start |
| **Vault Agent** | Many secrets, or secrets that need renewing while the app runs |

> Use `jq` to build JSON, never `sed`. Special characters in secrets will corrupt `sed`-edited JSON.
