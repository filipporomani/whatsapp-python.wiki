# Contacts & custom JSON

## Contacts

```python
contacts = [
    {
        "name": {
            "formatted_name": "Jane Doe",
            "first_name": "Jane",
            "last_name": "Doe",
        },
        "phones": [
            {"phone": "+1 555 000 1111", "type": "CELL", "wa_id": "15550001111"}
        ],
    }
]

client.send_contacts(contacts, recipient_id="39333…", sender="main")
```

`send_contacts` also accepts keyword-only `recipient=` (BSUID) and `recipient_type=`, see [Sending text](Sending-text).

See Meta’s [contacts object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#contacts-object).

## Custom JSON

Escape hatch for any `/messages` payload:

```python
client.send_custom_json(
    {
        "messaging_product": "whatsapp",
        "type": "text",
        "text": {"body": "Hello via custom JSON"},
    },
    recipient_id="39333…",
    sender="main",
)
```

If `recipient_id` is provided and the payload has no `to`, the library adds it. Since 5.1.0:

- `messaging_product: "whatsapp"` is added when the payload does not have it;
- the keyword-only `recipient=` (BSUID) is used as `recipient` when the payload has neither `to` nor `recipient`;
- your dict is never mutated.
