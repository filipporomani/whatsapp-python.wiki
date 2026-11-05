# Interactive messages

## Reply buttons (up to 3)

```python
client.send_reply_button(
    button={
        "type": "button",
        "body": {"text": "Choose an option"},
        "action": {
            "buttons": [
                {"type": "reply", "reply": {"id": "yes", "title": "Yes"}},
                {"type": "reply", "reply": {"id": "no", "title": "No"}},
            ]
        },
    },
    recipient_id="39333…",
    sender="main",
)
```

More than 3 buttons raises `ValueError`.

## List message

```python
client.send_button(
    button={
        "header": "Menu",
        "body": "Pick a row",
        "footer": "whatsapp-python",
        "action": {
            "button": "Open",
            "sections": [
                {
                    "title": "Section",
                    "rows": [
                        {
                            "id": "row-1",
                            "title": "First option",
                            "description": "Optional description",
                        }
                    ],
                }
            ],
        },
    },
    recipient_id="39333…",
    sender="main",
)
```

Row titles must stay within WhatsApp’s length limits (keep titles short; ~20 characters is a safe target).

`create_button(...)` builds the interactive payload used by `send_button`.

## CTA URL button (4.4.0)

```python
client.send_cta_url(
    body="Read the Cloud API docs",
    display_text="Open docs",
    url="https://developers.facebook.com/docs/whatsapp/cloud-api",
    recipient_id="39333…",
    header="Documentation",
    footer="Meta",
    sender="main",
)
```

## Handling replies

Inbound interactive replies arrive as `message.type == "interactive"`. Use `message.interactive` or `client.get_interactive_response(data)` — see [Parsing](Parsing).
