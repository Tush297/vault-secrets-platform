# 06 · High Availability and Operations

## HA layers

| Layer | Mechanism | Survives |
|---|---|---|
| Entry point | HAProxy pair + Keepalived (VRRP) floating VIP | Loss of either load balancer |
| Vault | 3-node Raft | Loss of any one node |
| Database | PostgreSQL streaming replication + Patroni auto-failover | Loss of the DB leader |
| DCS for Patroni | 3-node etcd | Loss of any one member |

## Failover tests performed

- [x] Keepalived: VIP moved to the backup node and back again (both directions)
- [x] Vault: leader election with standbys taking over
- [x] Patroni: leader switch, with HAProxy following the new leader (leader-aware health check)
- [x] Keycloak write path still working through a DB failover
- [x] Replica health: replication lag 0, timeline consistent after failover

**Two real catches during HA testing:**
1. A **diverged replica** after a failover was found and rebuilt, then re-validated under live failover.
2. A **read-only error** on the Keycloak write path (traffic routed to a replica) was fixed by routing PostgreSQL through Patroni's leader health endpoint.

## Backups

| Component | Method | Schedule |
|---|---|---|
| Vault | `vault operator raft snapshot save` | Daily (cron) |
| PostgreSQL | Full dump | Daily (cron) |
| Vaultwarden | Data directory archive | Daily (cron) |

Backups are staggered so they don't overlap.

## Daily health checks

```bash
# Vault
vault operator raft list-peers
vault status

# etcd
etcdctl --endpoints=<node1>:2379,<node2>:2379,<node3>:2379 endpoint health

# VIP on the active load balancer
ip addr show <iface> | grep <VIP>

# Patroni / replication
sudo patronictl -c /etc/patroni/patroni.yml list
sudo -u postgres psql -c 'SELECT application_name, state FROM pg_stat_replication;'
```

## Host hardening

- SSH hardening via a drop-in (`/etc/ssh/sshd_config.d/99-hardening.conf`)
- Services reachable only from the private network
- Audit logs root-readable only

## Handover documentation produced

| Document | Audience |
|---|---|
| Production runbook | Operators: procedures, file locations, cron jobs, health checks |
| Admin runbook | Keycloak / Vault admins |
| Team user guide + FAQ | Every team member: how to store, fetch and share secrets |
| Deferred-item docs | Future maintainers: what's parked and why |

Documents were generated programmatically as Word files with Node.js (`docx` library). All nine were later reviewed and corrected (stale names, wrong ports, a false SSO claim, and a leftover credential from a deleted bootstrap account, now redacted).
