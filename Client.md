# Client

## `WhatsApp` (sync)

```python
from whatsapp import WhatsApp

client = WhatsApp(
    token="EAAB...",
    phone_number_id={"main": "123456789012345"},
    verify_token="a-long-random-string",
    app_secret="YOUR_APP_SECRET",
    business_account_id="YOUR_WABA_ID",
)
```

### Constructor arguments

| Argument | Default | Meaning |
| --- | --- | --- |
| `token` | `""` (required) | Cloud API access token; empty raises `ValueError` |
| `phone_number_id` | `""` (required `dict`) | Map of sender keys → phone number IDs; must be a non-empty dict |
| `logger` | `True` | Enable package logging |
| `update_check` | `False` | Check PyPI for a newer version in a background thread |
| `verify_token` | `""` | Webhook handshake token; must be non-empty for verification to succeed |
| `debug` | `False` | Enable debug logs |
| `version` | `"v27.0"` | Graph API version; `"latest"` opts into discovery |
| `app_secret` | `None` | Meta app secret for `X-Hub-Signature-256`; falls back to `WHATSAPP_APP_SECRET` |
| `timeout` | `30.0` | Per-request timeout in seconds |
| `max_retries` | `2` | Retries on HTTP 429 / 503 |
| `business_account_id` | `None` | WABA id, needed for template and profile calls |
| `webhook_path` | `"/"` | Path the webhook is served on |
| `dedupe` | `True` | Skip duplicate webhook deliveries |
| `dedupe_size` | `2048` | Size of the in-memory dedupe store |
| `dedupe_store` | `None` | Custom store with `begin(key)` / `discard(key)` |

`app_secret` and everything after it are keyword-only. If no `app_secret` is configured a warning is logged and webhook signatures are not checked.

Useful attributes after init:

| Attribute | Description |
| --- | --- |
| `client.LATEST` | Resolved Graph API version (e.g. `v27.0`) |
| `client.base_url` | `https://graph.facebook.com/{version}` |
| `client.url` | Default `{base}/{phone_number_id}/messages` |
| `client.authorized` | `True` if the token is not rejected with HTTP 401 |

Create outbound messages:

```python
msg = client.create_message(to="39333…", content="Hi")
msg.send(sender="main")
```

## Closing the client

The sync client keeps a reusable `requests` session. Close it when done, or use a context manager:

```python
client.close()

with WhatsApp(token="EAAB...", phone_number_id={"main": "123…"}) as wa:
    wa.create_message(to="39333…", content="Hi").send(sender="main")
```

## `AsyncWhatsApp`

Same constructor. Calls are coroutines that you `await`; they return the response `dict` (or raise). See [Async](Async).

```python
from whatsapp import AsyncWhatsApp

async with AsyncWhatsApp(token="EAAB...", phone_number_id={"main": "123…"}) as client:
    await client.create_message(to="39333…", content="Hi").send(sender="main")
```

Use `await client.aclose()` instead of `close()` when not using `async with`.

## Multi-number sending

```python
client = WhatsApp(
    token="EAAB...",
    phone_number_id={
        "sales": "111111111111111",
        "support": "222222222222222",
    },
)

client.send_template("hello_world", "39333…", sender="sales")
client.send_image("https://…/pic.jpg", "39333…", sender="support")
```

If `sender` is omitted / unknown, the first dict value is used.

## Method overview

| Area | Methods |
| --- | --- |
| Text / templates | `create_message`, `send_template`, `send_custom_json` |
| Media | `send_image`, `send_video`, `send_audio`, `send_document`, `send_sticker`, `upload_media`, `query_media_url`, `download_media`, `delete_media` |
| Interactive | `send_button`, `send_reply_button`, `send_cta_url`, `create_button`, `send_flow`, `send_catalog_message`, `send_product`, `send_product_list`, `send_address_message`, `send_call_permission_request` |
| Location | `send_location`, `send_location_request` |
| Contacts | `send_contacts` |
| Management | `list_templates`, `create_template`, `delete_template`, `get_business_profile`, `update_business_profile` |
| Webhook helpers | `is_message`, `get_message`, `get_author`, `get_reaction`, … ([Parsing](Parsing)) |
| Server | `router`, `app`, `run`, decorators ([Webhooks](Webhooks)) |
