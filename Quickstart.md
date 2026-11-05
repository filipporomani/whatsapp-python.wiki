# Quickstart

Send a text message with the sync client:

```python
from whatsapp import WhatsApp

messenger = WhatsApp(
    token="EAAB...",
    phone_number_id={"main": "YOUR_PHONE_NUMBER_ID"},
    update_check=False,
)

msg = messenger.create_message(
    to="393331112222",  # country code, no +
    content="Hello from whatsapp-python 4.4.0!",
)
response = msg.send(sender="main")
print(response)
```

Successful responses look like:

```json
{
  "messaging_product": "whatsapp",
  "contacts": [{"input": "393331112222", "wa_id": "393331112222"}],
  "messages": [{"id": "wamid...."}]
}
```

## First message tips

1. Send a **template** first if you have never messaged that user (or the 24h window expired):

```python
messenger.send_template("hello_world", "393331112222", lang="en_US", sender="main")
```

2. After the user replies, free-form text/media/interactive messages work for ~24 hours.
3. Destination numbers are digits only (e.g. `39333…`), no `+` or spaces.

## Minimal webhook bot

```python
from whatsapp import WhatsApp

app = WhatsApp(
    token="EAAB...",
    phone_number_id={"main": "YOUR_PHONE_NUMBER_ID"},
    verify_token="verify-me",
    update_check=False,
)

@app.on_message
async def handle(message):
    message.mark_as_read(typing=True)
    message.reply("Got it!")

app.run(host="0.0.0.0", port=5000)
```

See [Webhooks](Webhooks) for Meta dashboard setup.
