# 07 · Lessons Learned

Real problems hit during the build, and how each was solved.

## Platform gotchas

| # | Problem | Root cause | Fix |
|---|---|---|---|
| 1 | AppRole login rejected from the app server | HAProxy terminates the connection at the VIP, so Vault sees **HAProxy's** IP, not the app's | Bind `secret_id_bound_cidrs` / `token_bound_cidrs` to **both** HAProxy node IPs so it survives Keepalived failover |
| 2 | Keycloak redirect URIs broken beyond repair | Realm technical name contained spaces | Rebuilt the realm with a lowercase slug; friendly name goes in *Display Name* |
| 3 | Any Keycloak user could read Vault secrets | OIDC role had no `bound_claims` | Added a groups mapper in Keycloak + `groups_claim` / `bound_claims` on the Vault role |
| 4 | `vault write` failed to set `bound_claims` | CLI can't parse a JSON string into a map field | Submitted the whole role as JSON via stdin heredoc |
| 5 | "Add predefined mapper" didn't offer Group Membership | It sits under a different menu | Client → Client scopes → dedicated scope → **Configure a new mapper** |
| 6 | Container would reuse a stale secret after reboot | Bare `docker run --restart always` replays the original env | Moved to a systemd unit with a fetch step in `ExecStartPre` |
| 7 | Vaultwarden admin panel silently disabled | No admin token had ever been set | Token generated, stored in Vault, injected at boot |
| 8 | Keycloak writes failing after DB failover | Traffic reaching a read-only replica | Leader-aware HAProxy routing via Patroni's health endpoint |

## Tooling rules

| Rule | Why |
|---|---|
| Use `jq`, never `sed`, to edit JSON | Special characters in secrets corrupt `sed` output |
| Don't trust `ansible --check` for shell-based installs | Dry-run can't predict shell/command task results; validate with real runs |
| Add `\|\| true` to ad-hoc `grep` in Ansible | `grep` exits 1 on no match, which Ansible reports as a failure |
| Keep the Vault binary off app nodes | Smaller footprint; `curl` + `jq` against the API is enough |
| Use separate inventory files and an explicit `-i` | Avoids touching existing infrastructure by accident |

## IBM Cloud and Terraform

| Rule | Detail |
|---|---|
| VPC address prefixes | Use `address_prefix_management = "manual"` with explicit prefix resources and `depends_on` on subnets |
| Resource groups | Pass as an ID via `data.ibm_resource_group.<name>.id`, not by name |
| Pin versions | Pin the Terraform version across the team to avoid provider/state drift |
| Monitoring agent key | Comes from the Monitoring UI (*Settings → Agent Access Keys*), not Secrets Manager |
| Monitoring agent logs | Check `/opt/draios/logs/draios.log` when the agent won't report |

## Process lessons

- **Verify, don't assume.** Several "done" items turned out to be broken on inspection (silent admin panel, missing group check, diverged replica). Real output beats confidence.
- **Negative tests matter as much as positive ones.** Proving that a token *can't* read other paths is what actually shows least privilege.
- **Rebuild beats fighting.** When a config is broken in a way that keeps spreading (the spaced realm name), a clean rebuild is faster and safer.
- **Credential hygiene applies to docs too.** Runbooks and examples get reviewed for leftover passwords, even "dead" ones.
- **Write for the person after you.** Every deferred decision is documented with its blocker, so nothing depends on memory.
