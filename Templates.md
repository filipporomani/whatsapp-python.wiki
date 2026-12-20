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

Keyword-only options (5.1.0):

- `policy="deterministic"` (any language policy string) adds `language.policy`; `lang` must match a language the template exists in.
- `recipient=` (BSUID) instead of `recipient_id`. Authentication templates must still go to a phone number (Meta error 131062).
- `recipient_type="individual"` (default) or `"group"`.

Official reference: [Send message templates](https://developers.facebook.com/docs/whatsapp/cloud-api/guides/send-message-templates).

## Managing templates

Template and business-profile calls need the WhatsApp Business Account ID. Without it they raise `ValueError`.

```python
wa = WhatsApp(
    token="EAAB...",
    phone_number_id={"main": "123456789012345"},
    business_account_id="YOUR_WABA_ID",
)

wa.list_templates(limit=100, status="APPROVED", name=None, after=None, before=None, fields=None)

wa.create_template(
    name="order_update",
    category="UTILITY",
    language="en_US",
    components=[{"type": "BODY", "text": "Your order {{1}} has shipped."}],
    allow_category_change=None,
)

wa.delete_template(name="order_update", hsm_id=None)
```

`create_template` has these extra keyword-only arguments, sent only when given:

| Argument | Meaning |
| --- | --- |
| `parameter_format` | `"NAMED"` or `"POSITIONAL"` (case-insensitive); anything else raises `ValueError` |
| `message_send_ttl_seconds` | Time-to-live of the message |
| `sub_category` | Template sub-category |
| `library_template_name`, `library_template_button_inputs`, `library_template_body_inputs` | Create a template from Meta's template library; `components` may then be omitted |

```python
wa.create_template(
    name="order_update",
    category="UTILITY",
    language="en_US",
    parameter_format="NAMED",
    components=[{"type": "BODY", "text": "Hi {{name}}, order {{order}} shipped.",
                 "example": {"body_text_named_params": [
                     {"param_name": "name", "example": "Jane"},
                     {"param_name": "order", "example": "A123"}]}}],
)
```

`list_templates` also takes `fields` (e.g. `"name,status"`) and the `before` cursor next to `after`.

To delete several templates at once pass `hsm_ids` (1 to 100 ids); it cannot be combined with `name` or `hsm_id`, and `delete_template` needs at least one of `name`, `hsm_id`, `hsm_ids` (otherwise `ValueError`):

```python
wa.delete_template(hsm_ids=["HSM_ID_1", "HSM_ID_2"])
```

`list_templates` returns Meta's JSON; paginate with `after`. Parse it with [`parse_templates`](Models). New templates are submitted for Meta's review. Errors raise typed exceptions ([Errors](Errors)).

## Business profile

```python
profile = wa.get_business_profile(fields=None, sender="main")
wa.update_business_profile(sender="main", about="Open 9–18, Mon–Fri")
```

- `get_business_profile` defaults to the fields `about,address,description,email,profile_picture_url,websites,vertical`. Parse with [`parse_business_profile`](Models).
- `update_business_profile(sender=None, **fields)` requires at least one field (`ValueError` otherwise) and validates input before any request (`ValueError`): only known profile fields; `about` 1 to 139 characters; `address` up to 256, `description` up to 512, `email` up to 128; `websites` a list of at most 2 URLs, each starting with `http://` or `https://` and up to 256 characters; `vertical` one of Meta's values (or an empty string).
- `sender` picks a number from the `phone_number_id` mapping.

On `AsyncWhatsApp`, `await` every call above.
