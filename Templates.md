# Templates

Template messages are required to open (or reopen) a conversation outside the 24-hour customer-service window. Templates must be approved in WhatsApp Manager.

```python
client.send_template(
    "hello_world",
    recipient_id="39333…",
    lang="en_US",
    sender="main",
)
```

## Components / variables

Pass Meta’s component structure when the template has variables:

```python
components = [
    {
        "type": "body",
        "parameters": [
            {"type": "text", "text": "Filippo"},
        ],
    }
]

client.send_template(
    "order_update",
    "39333…",
    components=components,
    lang="en_US",
    sender="main",
)
```

If you omit `components`, 4.4.0 does **not** send a null `components` field (cleaner Graph API payloads).

Official reference: [Send message templates](https://developers.facebook.com/docs/whatsapp/cloud-api/guides/send-message-templates).
