# What's new in 5.0.0

A security- and robustness-focused major release. Graph API default: **v27.0**.

## Breaking changes

- `update_check` defaults to `False` (no PyPI call on startup); `debug` defaults to `False`.
- The Graph API version is **pinned** to `v27.0` instead of scraped from Meta's docs. Use `version="latest"` to opt into discovery.
- Webhook verification failure returns **403** (plain text) instead of 200; an **empty `verify_token` never verifies**.
- Webhook deliveries are split per message/status: `on_event` receives one-event payloads.
- Handlers may be sync or async; sync handlers run in a threadpool.
- Async methods are coroutines using a shared `aiohttp` session; errors are raised as typed exceptions in both clients.
- `fastapi` / `uvicorn` moved to the `server` extra, `python-dotenv` to the `dotenv` extra; `bs4` and `requests_toolbelt` are no longer required.
- `download_media` refuses non-Meta URLs (`ValueError`) and derives the file extension from the MIME type.

## Security

- Signature verification via `app_secret` / `WHATSAPP_APP_SECRET` (`X-Hub-Signature-256`, constant-time).
- Constant-time verify-token comparison.
- Handler failures return a generic `500 Internal error`; details only in logs.
- Timeouts and retries on 429/503.
- The access token is only sent to Meta-owned https hosts.
- Media download file-handle leak fixed; logs use the `whatsapp` logger.

## New features

- Decorators: `on_text`, `on_image`, `on_video`, `on_audio`, `on_document`, `on_location`, `on_sticker`, `on_reaction`, `on_interactive`, `on_message_type`, `on_message`, `on_event`, `on_verification`, `on_status`.
- `StatusUpdate` and other [typed models](Models); `message.parsed`.
- `wa.router`, `wa.app`, `wa.run()`, `webhook_path` ([Webhooks](Webhooks)).
- De-duplication (`dedupe`, `dedupe_size`, `dedupe_store`).
- [Template management and business profile](Templates) (`business_account_id`).
- `close()` / `aclose()` and context managers; `timeout`, `max_retries`.
- Richer error details (`subcode`, `user_message`, `user_title`, `fbtrace_id`) — see [Errors](Errors).
- `py.typed` marker; CI on Python 3.10–3.13.

## Upgrade checklist

1. `pip install -U "whatsapp-python[server]"` (add `[dotenv]` if you load `.env`).
2. Set `app_secret` (or `WHATSAPP_APP_SECRET`) and a non-empty `verify_token`.
3. If you relied on the scraped Graph version, pin one or pass `version="latest"`.
4. If you relied on update checks or debug logs, pass `update_check=True` / `debug=True`.
5. Async code: drop the `Future` polling and `client.handle(...)`; just `await` and catch exceptions.
6. Sync code: wrap calls in `try/except` — errors raise, they are never returned.
7. Custom `on_event` code now gets one event per call.
8. `download_media` URLs must be on Meta-owned hosts.
9. Update monitoring: failed webhook verification is now 403.
