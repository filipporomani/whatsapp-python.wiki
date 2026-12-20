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

## Users with a username (BSUID)

Since 5.1.0 the parsers never raise on missing fields: they return `None`. Users who adopted a username may arrive without `from` / `wa_id`, so `get_mobile` / `get_author` can be `None` for them.

```python
user_id = client.get_user_id(data)              # business-scoped user id (BSUID), or None
username = client.get_username(data)            # username, or None
parent_id = client.get_parent_user_id(data)     # only when parent BSUIDs are enabled
phone_id = client.get_phone_number_id(data)     # business number that received the event
group_id = client.get_group_id(data)            # group id for group messages, or None
```

To answer such a user, send with `recipient=` (see [Sending text](Sending-text)).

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

All helpers return `None` when the field is missing.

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
