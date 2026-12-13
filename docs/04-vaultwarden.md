# 04 · Vaultwarden

Vaultwarden (a lightweight Bitwarden-compatible server) handles **human** secrets: shared logins for dashboards, vendor portals and similar.

## Setup

| Item | Configuration |
|---|---|
| Runtime | Docker container on `app-01`, managed by a **systemd unit** |
| Transport | HTTPS, fronted by HAProxy in TCP passthrough via the VIP |
| Organisation | One team organisation with **two owners** so it can't be orphaned |
| Sharing | A shared collection for team credentials |
| Clients | Official Bitwarden browser extension and web vault, both confirmed working |
| Admin token | Not stored on disk; fetched from Vault at every start (see [05](05-approle-secret-injection.md)) |

## Why systemd instead of `docker run --restart always`

The original container was started with a bare `docker run --restart always`. That has two problems:

1. Docker restarts the container with its **original** environment, so a secret fetched once would be reused forever, including after it expires or rotates.
2. There's no hook to run a "fetch fresh secret, then start" step.

Wrapping it in a systemd unit gives a proper `ExecStartPre` / `ExecStart` sequence, so every boot fetches a fresh credential from Vault.

## Notes

- Vaultwarden has its **own login**. It is *not* wired to Keycloak SSO; the user guide says so explicitly to avoid confusion.
- New-user signups stay open only until the whole team has registered, then get disabled as a hardening step.
- Invites by email need SMTP configured. Without it, invites have to be accepted manually.
