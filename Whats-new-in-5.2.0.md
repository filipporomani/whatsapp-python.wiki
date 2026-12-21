# What's new in 5.2.0

An additive release on top of 5.1.0. There are no breaking changes.

## New features

- **Filters** (`whatsapp.filters`): `text`, `image`, `video`, `audio`, `document`, `sticker`, `location`, `reaction`, `interactive`, `button_reply`, `type_`, `regex`, `contains`, `startswith`, `equals`, `sender` (phone number or BSUID), `callback_data`, `group`. Combine them with `&`, `|`, `~`. `on_message(handler=None, *, filters=None)` runs the first matching filtered handler instead of the type handlers. See [Filters & listeners](Filters-and-listeners).
- **Conversation listeners**: `wa.listen(...)`, `wa.cancel_listeners(...)` and `Message.wait_for_reply(...)` (coroutines on `AsyncWhatsApp`, blocking on `WhatsApp`). A thread-safe `ListenerRegistry`, plus `ListenerTimeout` and `ListenerCancelled`. A message that resolves a listener is not passed to the regular handlers unless you set `listener_consume=False`.
- **`background_handlers=True`**: the webhook answers 200 immediately and runs the handlers as background tasks, so a handler can wait for a reply without Meta retrying the delivery. Errors are logged without message content and the dedupe key is released so a retry reprocesses the event. The default behaviour is unchanged.
- **Flows management** (sync and async): `create_flow`, `update_flow_metadata`, `update_flow_json`, `list_flows`, `get_flow`, `get_flow_preview`, `list_flow_assets`, `download_flow_json`, `publish_flow`, `deprecate_flow`, `delete_flow`, `migrate_flows`. Ids are validated before they reach a URL, Flow JSON is checked locally (valid JSON object, at most 10 MB), and `strict=True` raises `FlowValidationError` when Meta reports `validation_errors`. `download_flow_json` fetches Meta's pre-signed URL without the access token. New models `Flow`, `FlowValidationIssue` and `parse_flows`. See [Flows management](Flows-management).
- Examples: `examples/conversation_listener.py`, `examples/flows_management.py`.

## How to use it

```python
from whatsapp import AsyncWhatsApp, ListenerTimeout, filters

wa = AsyncWhatsApp(
    token="YOUR_ACCESS_TOKEN",
    phone_number_id={"main": "YOUR_PHONE_NUMBER_ID"},
    verify_token="YOUR_VERIFY_TOKEN",
    app_secret="YOUR_APP_SECRET",
    business_account_id="YOUR_WABA_ID",   # needed for Flows management
    background_handlers=True,             # handlers may wait for the user
)

@wa.on_message(filters=filters.text & filters.startswith("/start"))
async def start(msg):
    await msg.reply("Your name?")
    try:
        answer = await msg.wait_for_reply(filters=filters.text, timeout=120)
    except ListenerTimeout:
        return
    await answer.reply(f"Hi {answer.content}!")
```

For the Flows calls see the example in [Flows management](Flows-management#example).

## Verified against the live Cloud API

On the test number, with the real 5.2.0 code: `list_flows`, `create_flow`, `update_flow_json` (a Flow JSON version Meta no longer supports was rejected and surfaced as `FlowValidationError`; version `7.2` was accepted with no validation errors), `get_flow`, `get_flow_preview`, `update_flow_metadata`, `list_flow_assets`, `download_flow_json`, `delete_flow`, and the async `get_flow` / `list_flows`. The Flow created for the test was deleted.

Listeners are covered by tests against a real local server with signed requests, not by a live Meta webhook.

## Not covered

- Building the Flow JSON from Python objects and answering encrypted Flow endpoint requests (data exchange).
- `publish_flow`, `deprecate_flow` and `migrate_flows` were not run live (they would make irreversible changes to the account); they are covered by mocked tests.
- If you mount `wa.router` in your own FastAPI app, pending listeners and background tasks are not cancelled on shutdown; call `wa.listeners.cancel()` yourself.
