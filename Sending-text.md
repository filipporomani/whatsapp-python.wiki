# Sending text

Preferred API: build a [`Message`](Message) and call `.send()`.

```python
from whatsapp import WhatsApp

client = WhatsApp(token="…", phone_number_id={"main": "…"}, update_check=False)

msg = client.create_message(
    to="393331112222",
    content="Hello! https://example.com",
)
print(msg.send(sender="main", preview_url=True))
```

## Link previews

Set `preview_url=True` (default) so WhatsApp may render a preview for the first `http(s)://` URL in the body.

## Custom JSON

For any Cloud API payload the helpers don’t cover yet:

```python
client.send_custom_json(
    {
        "messaging_product": "whatsapp",
        "recipient_type": "individual",
        "type": "text",
        "text": {"body": "Custom path"},
    },
    recipient_id="393331112222",
    sender="main",
)
```

## Recipient format

Use international digits **without** `+` or spaces: `393331112222`, not `+39 333 111 2222`.
