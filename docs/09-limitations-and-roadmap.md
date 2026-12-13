# 09 · Known Limitations and Roadmap

Stated plainly, because an honest list of gaps is part of a good handover.

## Known limitations

| Limitation | Impact | Fix |
|---|---|---|
| Keycloak and Vaultwarden run as single instances on one app node | If that node fails, SSO and the password manager go down (data stays safe in the HA database) | Add a second app node behind HAProxy |
| Not all endpoints use TLS yet | Internal traffic on a private network only, but still not ideal | Issue certs from the internal CA for every service |
| No SMTP configured | Email invites and notifications don't send | Configure an SMTP relay |
| Vault not reachable from outside the private network | Cloud VMs outside the network can't use AppRole directly | Options: a Vault Agent on a bastion, a secrets-sync job, or a cloud-native secrets manager for those hosts |

## Roadmap

| Phase | Item | Status |
|---|---|---|
| 4 | Microsoft 365 / Entra ID SSO federated into Keycloak | Waiting on a directory app registration |
| — | GitHub auth method for Vault | Deferred: depends on org structure, network egress and 2FA parity decisions |
| — | Disaster-recovery restore drill | Backups scheduled; restore to be proven |
| — | Disable Vaultwarden open signups | After all team members have registered |
| — | Keycloak self-registration (company domain only) | Only safe now that Vault enforces group claims |
| — | Roll AppRole out to more applications | Pilot pattern documented and reusable |
