# Webhooks & events

The client embeds a **FastAPI** app. Call `run()` to serve webhook verification + inbound messages.

## Configure Meta

1. Deploy a publicly reachable HTTPS URL (ngrok, Cloudflare Tunnel, Fly, Heroku, …)
2. In Meta App → WhatsApp → Configuration → Webhooks:
   - Callback URL: `https://your.domain/`
   - Verify token: the same string you pass as `verify_token`
   - Subscribe to the `messages` field

Reference: [Set up webhooks](https://developers.facebook.com/docs/whatsapp/cloud-api/guides/set-up-webhooks).

## Event handlers

Handlers must be **async**.

```python
from whatsapp import WhatsApp

app = WhatsApp(
    token="EAAB...",
    phone_number_id={"main": "123456789012345"},
    verify_token="verify-me",
    update_check=False,
)

@app.on_message
async def on_message(message):
    # message is Message (or AsyncMessage for AsyncWhatsApp)
    print(message.sender, message.type, message.content)
    message.mark_as_read(typing=True)
    message.reply(f"You said: {message.content}")

@app.on_verification
async def on_verification(challenge):
    # challenge is str on success, False on failure
    print("verified" if challenge else "verification failed")

@app.on_event
async def on_event(payload):
    # Called for messages and verification outcomes
    ...

app.run(host="0.0.0.0", port=5000)
```

| Handler | When | Argument |
| --- | --- | --- |
| `on_message` | Inbound user message | `Message` / `AsyncMessage` |
| `on_verification` | Webhook verify GET | challenge `str` or `False` |
| `on_event` | Either of the above | same argument as the specific handler |

Listening is optional — you can still send with the client without running a webhook.

## Standalone webhook

Prefer the built-in FastAPI server for new projects. Older Flask-style examples live under [`examples/standalone_hook.py`](https://github.com/filipporomani/whatsapp-python/blob/main/examples/standalone_hook.py) in the repo.
