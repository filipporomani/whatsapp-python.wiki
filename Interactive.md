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

`send_reply_button` validates Meta's limits **before** any request and raises `ValueError` when:

- `action.buttons` is missing or empty, or has more than 3 buttons;
- a button has no `reply.id` or `reply.title`;
- a title is longer than 20 characters, or an id is longer than 256 characters;
- ids or titles are not unique.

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

`create_button(...)` no longer sends `"action": null`. Row titles must stay within WhatsApp’s length limits (keep titles short; ~20 characters is a safe target).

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

The header may be a string (text header) or a mapping passed through untouched, which allows image, video and document headers (5.1.0):

```python
client.send_cta_url(
    body="See the catalogue",
    display_text="Open",
    url="https://example.com/catalogue",
    recipient_id="39333…",
    header={"type": "image", "image": {"link": "https://example.com/a.png"}},
    sender="main",
)
```

## Flows

`send_flow` takes either `flow_id` or `flow_name`, and since 5.1.0 a `mode` (`"draft"` or `"published"`, Meta's default) to choose which Flow version is sent:

```python
client.send_flow(
    body="Book an appointment",
    recipient_id="39333…",
    flow_cta="Start",
    flow_id="YOUR_FLOW_ID",
    mode="draft",
    sender="main",
)
```

To create, update, validate, preview and delete the Flows themselves from Python, see [Flows management](Flows-management) (5.2.0).

## Call permission request

`send_call_permission_request(recipient_id, body=...)` no longer sends `header` / `footer`: Meta does not support them for call permission requests. Passing them still works but raises a `DeprecationWarning` and they are ignored.

## Users with a username

All interactive senders accept keyword-only `recipient=` (BSUID) and `recipient_type=`, see [Sending text](Sending-text).

## Handling replies

Inbound interactive replies arrive as `message.type == "interactive"`. Use `message.interactive` or `client.get_interactive_response(data)` — see [Parsing](Parsing).
