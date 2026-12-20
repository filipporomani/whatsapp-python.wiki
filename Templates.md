# Templates

Template messages are required to open (or reopen) a conversation outside the 24-hour customer-service window. Templates must be approved in WhatsApp Manager.

## Sending

```python
client.send_template(
    "hello_world",
    recipient_id="39333…",
    lang="en_US",
    sender="main",
)
```

### Components / variables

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

If you omit `components`, no `components` field is sent.

Official reference: [Send message templates](https://developers.facebook.com/docs/whatsapp/cloud-api/guides/send-message-templates).

## Managing templates

Template and business-profile calls need the WhatsApp Business Account ID. Without it they raise `ValueError`.

```python
wa = WhatsApp(
    token="EAAB...",
    phone_number_id={"main": "123456789012345"},
    business_account_id="YOUR_WABA_ID",
)

wa.list_templates(limit=100, status="APPROVED", name=None, after=None)

wa.create_template(
    name="order_update",
    category="UTILITY",
    language="en_US",
    components=[{"type": "BODY", "text": "Your order {{1}} has shipped."}],
    allow_category_change=None,
)

wa.delete_template(name="order_update", hsm_id=None)
```

`list_templates` returns Meta's JSON; paginate with `after`. Parse it with [`parse_templates`](Models). New templates are submitted for Meta's review. Errors raise typed exceptions ([Errors](Errors)).

## Business profile

```python
profile = wa.get_business_profile(fields=None, sender="main")
wa.update_business_profile(sender="main", about="Open 9–18, Mon–Fri")
```

- `get_business_profile` defaults to the fields `about,address,description,email,profile_picture_url,websites,vertical`. Parse with [`parse_business_profile`](Models).
- `update_business_profile(sender=None, **fields)` requires at least one field (`ValueError` otherwise).
- `sender` picks a number from the `phone_number_id` mapping.

On `AsyncWhatsApp`, `await` every call above.
