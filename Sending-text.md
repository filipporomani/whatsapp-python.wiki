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

## Users with a username (`recipient=`)

Meta omits the phone number for users who adopted a username and expects `recipient` (their business-scoped user id, BSUID) instead of `to`. Every sender accepts keyword-only `recipient=` (and `recipient_type=`, `"individual"` by default or `"group"` with a group id as `recipient_id`). If both `recipient_id` and `recipient` are given, `recipient_id` (`to`) wins; if neither is given a `ValueError` is raised.

```python
client.send_image(
    "https://example.com/photo.jpg",
    recipient="BSUID_OF_USER",
    sender="main",
)
client.send_template("hello_world", recipient="BSUID_OF_USER", sender="main")
```

Authentication templates must still go to a phone number (Meta error 131062). Inside a webhook handler, `message.reply()` already addresses the right user, see [Message](Message).

## Recipient format

`send_custom_json` adds `messaging_product: "whatsapp"` when it is missing and never mutates your dict (see [Contacts & custom JSON](Contacts-and-custom)).

Use international digits **without** `+` or spaces: `393331112222`, not `+39 333 111 2222`.
