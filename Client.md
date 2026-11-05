# Client

## `WhatsApp` (sync)

```python
from whatsapp import WhatsApp

client = WhatsApp(
    token="EAAB...",
    phone_number_id={"main": "123456789012345"},
    logger=True,
    update_check=True,
    debug=False,
    version="latest",
    verify_token="",
)
```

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

## `AsyncWhatsApp`

Same constructor. Sending methods return an `asyncio.Future` after being awaited once (fire-and-forget style). See [Async](Async).

```python
from whatsapp import AsyncWhatsApp

client = AsyncWhatsApp(
    token="EAAB...",
    phone_number_id={"main": "123456789012345"},
    update_check=False,
    version="v27.0",
)
```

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
| Interactive | `send_button`, `send_reply_button`, `send_cta_url`, `create_button` |
| Location | `send_location`, `send_location_request` |
| Contacts | `send_contacts` |
| Webhook helpers | `is_message`, `get_message`, `get_author`, `get_reaction`, … |
| Server | `on_message`, `on_event`, `on_verification`, `run` |
