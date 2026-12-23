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
| `version` | `"v27.0"` | Graph API version; `"v27.0"`, `"27.0"` and `27.0` are normalised to `v27.0`; `"latest"` opts into discovery; invalid values raise `ValueError` |
| `app_secret` | `None` | Meta app secret for `X-Hub-Signature-256`; falls back to `WHATSAPP_APP_SECRET` |
| `timeout` | `30.0` | Per-request timeout in seconds |
| `max_retries` | `2` | Retries on HTTP 429 / 503 |
| `retry_backoff` | `0.5` | Base delay in seconds for retries (keyword-only, non-negative number; negative, non-numeric and NaN raise `ValueError`) |
| `business_account_id` | `None` | WABA id, needed for template and profile calls |
| `webhook_path` | `"/"` | Path the webhook is served on |
| `dedupe` | `True` | Skip duplicate webhook deliveries |
| `dedupe_size` | `2048` | Size of the in-memory dedupe store |
| `background_handlers` | `False` | Answer 200 to Meta immediately and run the handlers as background tasks ([Filters & listeners](Filters-and-listeners#background_handlers)) |
| `listener_consume` | `True` | A message that resolves a listener is not passed to the regular handlers; `False` runs them too ([Filters & listeners](Filters-and-listeners#listener_consume)) |
| `dedupe_store` | `None` | Custom store with `begin(key)` / `discard(key)` (sync or async), e.g. `RedisDedupe` / `AsyncRedisDedupe` from `whatsapp.dedupe` ([Webhooks](Webhooks#de-duplication)) |

`app_secret` and everything after it are keyword-only. If no `app_secret` is configured a warning is logged and webhook signatures are not checked.

Useful attributes after init:

| Attribute | Description |
| --- | --- |
| `client.LATEST` | Resolved Graph API version (e.g. `v27.0`) |
| `client.base_url` | `https://graph.facebook.com/{version}` |
| `client.url` | Default `{base}/{phone_number_id}/messages` |
| `client.authorized` | `False` only when the token is rejected (see below), else `True` |

### `authorized`

Calls `GET {base_url}/{phone_number_id}?fields=id`. It is `False` only for HTTP 401 or Graph error codes `190`, `0` and `104` (token not accepted); a 200 or any other error (e.g. a permission error) means the token itself is valid, so it is `True`. A network failure returns `False` instead of raising. The result is cached for 60 seconds.

### Graph API version

The `version` argument is normalised (since 5.3.0): `"v27.0"`, `"27.0"` and `27.0` all become `"v27.0"`, and `"latest"` is unchanged. `""`, `None`, `"abc"`, `"v"` and `"27"` (no minor part) raise `ValueError`; before 5.3.0 `""` silently used the default.

`version="latest"` scrapes Meta's changelog pages for the latest version (falling back to the pinned default if discovery fails).

### Retries and backoff

HTTP 429 and 503 are retried up to `max_retries` times. The wait honours a valid `Retry-After` header (capped at 30 s); otherwise it is `retry_backoff * 2**attempt` seconds, with a default base of `0.5`. Since 5.3.0 `retry_backoff` is a keyword-only constructor option (before, it was only an attribute) and rejects negative, non-numeric and NaN values:

```python
client = WhatsApp(token="YOUR_TOKEN", phone_number_id={"main": "123456789012345"}, retry_backoff=1.0)
```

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
| Media | `send_image`, `send_video`, `send_audio`, `send_document`, `send_sticker`, `upload_media`, `get_media`, `query_media_url`, `download_media`, `delete_media` |
| Interactive | `send_button`, `send_reply_button`, `send_cta_url`, `create_button`, `send_flow`, `send_catalog_message`, `send_product`, `send_product_list`, `send_address_message`, `send_call_permission_request` |
| Location | `send_location`, `send_location_request` |
| Contacts | `send_contacts` |
| Flows | `create_flow`, `list_flows`, `get_flow`, `publish_flow`, … ([Flows management](Flows-management)) |
| Listeners | `listen`, `cancel_listeners` ([Filters & listeners](Filters-and-listeners)) |
| Management | `list_templates`, `create_template`, `delete_template`, `get_business_profile`, `update_business_profile` |
| Webhook helpers | `is_message`, `get_message`, `get_author`, `get_reaction`, … ([Parsing](Parsing)) |
| Server | `router`, `app`, `run`, decorators ([Webhooks](Webhooks)) |
