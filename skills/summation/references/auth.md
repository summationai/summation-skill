# Auth Reference

The skill must use public `sum-api` authentication only.

## Supported Runtime Inputs

Bearer token:

```bash
SUM_API_ACCESS_TOKEN=...
```

M2M credentials:

```bash
SUM_API_CLIENT_ID=...
SUM_API_CLIENT_SECRET=...
SUM_API_M2M_SCOPE="agent:read agent:write"
```

Base URL:

```bash
SUM_API_BASE_URL=https://sandbox-api.summation.com
```

Local config file (TOML, shared with `sumcli` — both tools read and write the same file):

```text
~/.summation/summation-config
```

Named profiles in one file, with `[_meta]` holding the active profile:

```toml
[_meta]
active_profile = "shared-sandbox"

[shared-sandbox]
base_url = "https://sandbox-api.summation.com"
client_id = "..."
client_secret = "..."
m2m_scope = "agent:read agent:write"

[fanatics-prod]
base_url = "https://api-fanatics.summation.com"
client_id = "..."
client_secret = "..."
m2m_scope = "agent:read agent:write"
```

Select a profile with `SUM_API_PROFILE`, `SUMMATION_PROFILE`, `_meta.active_profile`, or the helper's `--profile` flag. Environment variables still override values from the selected profile. Extra keys written by `sumcli` (cached `access_token`, `token_expires_at`, `default_project`) are preserved untouched by the helper.

Useful profile commands:

```bash
python3 scripts/sum_api.py profiles
python3 scripts/sum_api.py use-profile shared-sandbox
python3 scripts/sum_api.py configure --profile fanatics-prod --activate
```

Set `SUMMATION_CONFIG_FILE` to point the helper (and `sumcli`) at a specific config file.

The helper reads settings in this order:

1. Environment variables.
2. `SUMMATION_CONFIG_FILE`.
3. `~/.summation/summation-config`.

Use file mode `0600` for files that contain secrets.

## M2M Flow

When `SUM_API_ACCESS_TOKEN` is absent and M2M credentials are present, exchange the client credentials through:

```text
POST /v1/auth/m2m/token
```

The token exchange is sent as `application/x-www-form-urlencoded`, not JSON. Normal sum-api calls still use JSON bodies.

The returned access token is used as:

```text
Authorization: Bearer <access_token>
```

The client ID and secret are caller-owned inputs. The skill can read them from the local config file, but the installer never writes secrets and the config lives outside the repo at `~/.summation/summation-config`.

## Identity Rules

- The service principal identity is resolved by `sum-api` and auth-service.
- Organization identity must come from trusted token claims and auth-service resolution.
- Do not accept caller-provided `x-org-id`, `x-user-id`, `x-tenant-id`, or similar headers as trusted identity.
- If an operation targets an org or project, verify it is consistent with the authenticated principal by relying on the API response or error.

## Troubleshooting

- `401` usually means missing, expired, or invalid credentials.
- `403` usually means the token is valid but the principal lacks permission.
- `404` can mean the resource does not exist or is not visible to the principal.
- `429` means retry with jitter and respect any retry headers.
- On macOS, `certificate verify failed` usually means Python cannot find a CA bundle. Set `SSL_CERT_FILE` to a CA bundle path or install `certifi` in the Python environment running the skill helper.
