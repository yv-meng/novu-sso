# Novu Notification Hub (novu-sso)

TOS 7 Deb application (iframe / `.sock`): a TOS-authenticated gateway, access-audit portal and
webhook event bridge for Novu.

## Integration points

- **TOS authentication**: platform `Cookie` + `X-Csrf-Token` headers required (HTTP 401 otherwise).
- **Upstream health probe**: `GET /api/v1/health-check` probes the configured upstream Novu
  `/v1/health-check` endpoint (default `http://127.0.0.1:3000`).
- **Webhook bridge**: `POST /v2/proxy/novu-sso/api/webhook` normalizes Novu event payloads
  (`type`/`action` or `event` strings; `notification`/`workflow`/`subscriber`/`integration`/`topic`/`user`/`data` blocks):
  - notifications: `notification-sent`/`notification-read` (low), `notification-event`/`notification-deleted` (medium), `notification-failed` (high)
  - workflows: `workflow-created`/`workflow-updated` (low), `workflow-deleted`/`workflow-event` (medium), `workflow-failed` (high)
  - subscribers: `subscriber-created`/`subscriber-updated` (medium), `subscriber-deleted`/`subscriber-error` (high)
  - integrations / topics / config: `integration-*`, `topic-*`, `config-*`
  - users / auth: `user-created`/`user-updated` (medium), `user-deleted`/`login-failed` (high), `login-success` (low)
- **Audit**: `GET /api/audit` records access and normalized webhook events (JSONL, 2 MB rotation).

## Build / test

```bash
python3 gateway-kit/generate.py --app=novu-sso --name="Novu Notification Hub" \
  --adapter=novu --upstream=http://127.0.0.1:3000 \
  --repo=https://github.com/yv-meng/novu-sso --version=1.0.0
python3 test_deb_local.py novu-sso <work_dir>
```

## Runtime permissions

| Permission / path | Purpose |
|---|---|
| Unix socket `/var/api/novu-sso.sock` | TOS platform proxy |
| `/usr/local/novu-sso/data`, `logs` | config + audit logs |
| system user/group `novu-sso` (created by postinst) | isolated runtime |
| Shared Folder: None | no shared folders used |
