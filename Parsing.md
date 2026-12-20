# Parsing webhooks

Helpers are available as static methods on the client.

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
| reaction | `get_reaction(data)` |

Inside a handler these are already hydrated on the `Message` object (`message.content`, `message.image`, `message.reaction`, …).

## Typed models

For attribute access instead of dicts, use the dataclasses in [Models](Models):

```python
from whatsapp import InboundMessage, StatusUpdate, SendResult, Template, BusinessProfile
from whatsapp import parse_templates, parse_business_profile

parsed = InboundMessage.from_payload(data)      # None if there is no message
parsed = message.parsed                          # same, from a Message in a handler
status = StatusUpdate.from_dict(raw_status)
sent = SendResult.from_dict(response)            # message_ids, contacts
templates = parse_templates(wa.list_templates())     # list[Template]
profile = parse_business_profile(wa.get_business_profile())  # BusinessProfile
```

## Reactions

```python
@client.on_reaction
def on_reaction(message):
    print(message.reaction)  # {"message_id": "wamid…", "emoji": "👍"}
```
