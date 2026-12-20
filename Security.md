# Security

## Webhook hardening checklist

- [ ] Set `app_secret` (or `WHATSAPP_APP_SECRET`) so `X-Hub-Signature-256` is verified; bad/missing signatures get `403`. A startup warning means it is **not** set.
- [ ] Use a long random, non-empty `verify_token`. An empty one never verifies.
- [ ] Serve the webhook over HTTPS only.
- [ ] Keep `dedupe=True` (or supply a shared `dedupe_store` for multiple workers) so retried deliveries don't run twice.
- [ ] Keep handlers idempotent and fast; do slow work in a background task.
- [ ] Don't echo exception details to Meta: errors already return a generic `500 Internal error`.
- [ ] Mount `wa.router` on a dedicated `webhook_path` and restrict other routes separately.

## Token handling

- Load `token` and `app_secret` from environment variables or a secret manager, never from source control.
- Prefer a system-user token over the 24h dashboard token.
- The token is only sent to Meta-owned https hosts (`facebook.com`, `fbcdn.net`, `whatsapp.net`, `whatsapp.com`, `fbsbx.com`); `download_media` raises `ValueError` for anything else.
- If a token leaks, rotate it in Meta Business settings and redeploy.

```python
import os
from whatsapp import WhatsApp

wa = WhatsApp(
    token=os.environ["WHATSAPP_TOKEN"],
    phone_number_id={"main": os.environ["WHATSAPP_PHONE_ID"]},
    verify_token=os.environ["WHATSAPP_VERIFY_TOKEN"],
    app_secret=os.environ.get("WHATSAPP_APP_SECRET"),
)
```

## Logging policy

- The library logs to the `whatsapp` logger only, never the root logger; configure it in your app.
- Request/response bodies and webhook payloads are **not** logged (they contain phone numbers and message content); only status codes and ids.
- `debug=True` enables debug-level logs; keep it off in production. `logger=False` silences the package.
- Avoid logging `message.data` or `StatusUpdate.raw` yourself in production.

## Network behaviour

Requests have a timeout (default 30 s) and retry only on 429/503. The async client honours proxy environment variables (`HTTPS_PROXY`, `NO_PROXY`).
