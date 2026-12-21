# Typed models

`whatsapp.models` provides small frozen dataclasses over webhook payloads and API responses. All are importable from `whatsapp` directly. Every model keeps the original dict in `.raw` (except the small content classes), and parsers tolerate missing fields.

| Model | Built with | Main fields |
| --- | --- | --- |
| `InboundMessage` | `from_payload(data)`, `from_message(msg, contacts)`, or `message.parsed` | `id`, `from_`, `timestamp`, `type`, `contact`, `text`, `image`, `video`, `audio`, `document`, `sticker`, `location`, `reaction`, `interactive`, `context_message_id`, `from_user_id`, `group_id`, `parent_user_id`, `button`, `order`, `contacts`, `system`, `unsupported`, `errors`, `referral`, `forwarded`, `frequently_forwarded`, `raw` |
| `Contact` | `from_dict` | `wa_id`, `name`, `user_id`, `username`, `parent_user_id` |
| `TextContent` | `from_dict` | `body` |
| `MediaContent` | `from_dict` | `id`, `mime_type`, `sha256`, `caption`, `filename`, `voice`, `url`, `animated` |
| `LocationContent` | `from_dict` | `latitude`, `longitude`, `name`, `address`, `url` |
| `ReactionContent` | `from_dict` | `message_id`, `emoji` |
| `InteractiveReply` | `from_dict` | `kind`, `id`, `title`, `description`, `payload_json`, `retailer_id` |
| `ButtonContent` | `from_dict` | `payload`, `text` |
| `OrderContent` | `from_dict` | `catalog_id`, `text`, `product_items` |
| `SystemContent` | `from_dict` | `body`, `type`, `new_wa_id`, `user_id`, `previous_user_id` |
| `ReferralContent` | `from_dict` | `source_url`, `source_id`, `source_type`, `body`, `headline`, `media_type`, `image_url`, `video_url`, `thumbnail_url`, `ctwa_clid`, `welcome_message` |
| `StatusUpdate` | `from_dict` | `id`, `status`, `recipient_id`, `timestamp`, `conversation`, `pricing`, `errors`, `recipient_user_id`, `recipient_parent_user_id`, `recipient_type`, `recipient_participant_id`, `recipient_participant_user_id`, `group_id`, `biz_opaque_callback_data`, `failed` (property) |
| `SendResult` | `from_dict` | `message_ids`, `contacts`, `raw` |
| `Template` | `from_dict` | `id`, `name`, `status`, `category`, `language`, `components`, `raw` |
| `BusinessProfile` | `from_dict` | `about`, `address`, `description`, `email`, `websites`, `vertical`, `profile_picture_url`, `raw` |

Helpers: `parse_templates(response) -> list[Template]` and `parse_business_profile(response) -> BusinessProfile`.

## Inbound messages

```python
@wa.on_message
def on_message(message):
    m = message.parsed            # InboundMessage | None
    if m is None:
        return
    if m.text:
        print(m.from_, m.contact.name if m.contact else None, m.text.body)
    elif m.image:
        print(m.image.id, m.image.mime_type, m.image.caption)
    elif m.interactive:
        print(m.interactive.kind, m.interactive.id, m.interactive.title)
```

Only the field matching `type` is set; the others are `None`. Users with a username may have no `from_` when Meta omits `from`; use `from_user_id` / `contact.user_id` / `contact.username` instead (5.1.0). Statuses are de-duplicated and contact matching works for batches that mix phone-number and username users.

## Status updates

```python
@wa.on_status
def on_status(status):            # StatusUpdate
    if status.failed:
        print(status.id, status.recipient_id, status.errors)
```

## Send results, templates, profile

```python
from whatsapp import SendResult, parse_templates, parse_business_profile

result = SendResult.from_dict(wa.send_template("hello_world", "39333…"))
print(result.message_ids)

for t in parse_templates(wa.list_templates(status="APPROVED")):
    print(t.name, t.language, t.category)

print(parse_business_profile(wa.get_business_profile()).about)
```

## Flows

`Flow`, `FlowValidationIssue` and `parse_flows` (in `whatsapp.models`) give typed access to the responses of the Flows management calls (5.2.0). See [Flows management](Flows-management#models).
