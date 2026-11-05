# Message

`Message` (sync) and `AsyncMessage` (async) wrap either:

- an **outbound** message you build, or
- an **inbound** webhook payload

```python
from whatsapp import WhatsApp

client = WhatsApp(token="…", phone_number_id={"main": "…"})

# Outbound
msg = client.create_message(to="39333…", content="Hello")
msg.send(sender="main")

# Inbound (inside a webhook handler)
@client.on_message
async def on_message(message):
    print(message.sender, message.content, message.type)
```

## Properties

| Property | Meaning |
| --- | --- |
| `id` | WhatsApp message id (`wamid…`) when available |
| `to` | Recipient / chat id |
| `sender` | Inbound author (`from`), falls back to `to` |
| `content` | Text body when type is `text` |
| `type` | `text`, `image`, `audio`, `video`, `document`, `location`, `interactive`, `reaction`, … |
| `name` | Contact profile name (inbound) |
| `data` | Raw webhook payload (inbound) |
| `image` / `video` / `audio` / `document` / `location` / `interactive` / `reaction` / `sticker` | Typed payloads when present |

## Send text

```python
msg = client.create_message(to="39333…", content="Hello world")
msg.send(sender="main", preview_url=True)
```

## Reply (contextual)

```python
@client.on_message
async def on_message(message):
    message.reply("Thanks — got your message.")
```

## React

```python
message.react("👍")
```

## Mark as read + typing indicator (4.4.0)

```python
# Blue ticks only
message.mark_as_read()

# Blue ticks + typing bubble (~25s or until you reply)
message.mark_as_read(typing=True)

# Same as mark_as_read(typing=True)
message.show_typing()
```

Only use a typing indicator when you will actually reply. Meta dismisses it after your next outbound message or ~25 seconds.

## Async equivalents

```python
from whatsapp import AsyncWhatsApp
import asyncio

client = AsyncWhatsApp(token="…", phone_number_id={"main": "…"}, update_check=False)
msg = client.create_message(to="39333…", content="async hi")

async def main():
    fut = await msg.send(sender="main")
    while not fut.done():
        await asyncio.sleep(0.05)
    print(fut.result())

asyncio.run(main())
```
