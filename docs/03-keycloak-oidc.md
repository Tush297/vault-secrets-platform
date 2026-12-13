# 03 · Keycloak and Vault OIDC

Keycloak is the single source of truth for **who** someone is and **what** they may access.

## Realm setup

| Setting | Configuration |
|---|---|
| Realm | Dedicated realm (technical name lowercase, no spaces, e.g. `example-org`) |
| MFA | **Mandatory TOTP**: "Configure OTP" set as a default required action for every new user |
| RBAC | Groups map to roles; access decisions are made by group membership |
| Brute force | Detection enabled |
| Events | Admin and user event logging enabled |
| Admin | Permanent admin in the master realm; temporary bootstrap admin deleted |

## Leaver kill-switch

Disabling a user and revoking their sessions in Keycloak **blocks access to every connected service at once**. This was tested end to end, not assumed.

## Vault ↔ Keycloak OIDC

Engineers log into Vault's web UI through Keycloak. There are no Vault passwords, and no SSH or CLI is needed for day-to-day use.

| Setting | Value | Why |
|---|---|---|
| Client type | Confidential | Client secret held by Vault only |
| Flow | Authorization Code only | |
| Direct access grants | **Off** | Turning them on would bypass the login page, and with it MFA |
| Redirect URIs | Explicit list (UI callback + CLI localhost callback) | No wildcards |

```mermaid
sequenceDiagram
    participant U as User
    participant V as Vault UI
    participant K as Keycloak
    U->>V: Sign in with OIDC
    V->>K: Redirect (auth code flow)
    K->>U: Password + TOTP
    K->>V: ID token (incl. groups claim)
    V->>V: Check bound_claims (group)
    V->>U: Token with it-viewer policy
```

## Closing the group-scoping gap

**Finding.** During a review, the Vault OIDC role turned out to have **no group check**: `bound_claims` was empty. *Any* successful Keycloak login got read access, whatever the user's group. Enabling self-registration on top of that would have meant "create an account" was the only step between a stranger and project secrets.

**Fix (done before even considering self-registration):**

1. Added a **Group Membership** protocol mapper to the Vault client's dedicated scope in Keycloak (claim name `groups`, full path off).
2. Confirmed the claim appears in the token using Keycloak's client-scope **Evaluate** tab for a test user.
3. Updated the Vault role, submitting it as JSON because the CLI won't parse a map field from a `key=value` string:

```bash
vault write auth/oidc/role/default - <<EOF
{
  "bound_audiences": "vault",
  "allowed_redirect_uris": [
    "https://vault.internal/ui/vault/auth/oidc/oidc/callback",
    "http://localhost:8250/oidc/callback"
  ],
  "user_claim": "sub",
  "groups_claim": "groups",
  "bound_claims": { "groups": "IT-Team" },
  "policies": "it-viewer"
}
EOF
```

**Verification plan:**
- A user in the authorised group can still log in (no regression).
- A user in **no** group gets refused by Vault even after a successful Keycloak login and MFA.

## Rules learned the hard way

- **Never use spaces in realm or client technical names.** A realm created with spaces broke every redirect URI beyond repair; it was rebuilt from scratch. Use a lowercase slug for the technical name and set the friendly name in *Display Name*.
