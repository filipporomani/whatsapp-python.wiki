# Parsing webhooks

Helpers are available as static methods on the client (and duplicated under sync/async modules).

```python
data = request_json  # raw webhook body

if client.changed_field(data) != "messages":
    return

if not client.is_message(data):
    status = client.get_delivery(data)  # e.g. sent / delivered / read / played
    return

msg_type = client.get_message_type(data)
author = client.get_author(data)
mobile = client.get_mobile(data)
name = client.get_name(data)
msg_id = client.get_message_id(data)
```

## By type

| Type | Helper |
| --- | --- |
| text | `get_message(data)` → body string |
| image | `get_image(data)` |
| video | `get_video(data)` |
| audio | `get_audio(data)` |
| document | `get_document(data)` |
| sticker | `get_sticker(data)` |
| location | `get_location(data)` |
| interactive | `get_interactive_response(data)` |
| reaction | `get_reaction(data)` **(4.4.0)** |

Inside an `on_message` handler these are already hydrated on the `Message` object (`message.content`, `message.image`, `message.reaction`, …).

## Reactions (4.4.0)

```python
@client.on_message
async def on_message(message):
    if message.type == "reaction":
        print(message.reaction)  # {"message_id": "wamid…", "emoji": "👍"}
```
