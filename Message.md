# Message

`Message` (sync) and `AsyncMessage` (async) wrap either:

- an **outbound** message you build, or
- an **inbound** webhook event (one message per object)

```python
from whatsapp import WhatsApp

client = WhatsApp(token="…", phone_number_id={"main": "…"})

# Outbound
msg = client.create_message(to="39333…", content="Hello")
msg.send(sender="main")

# Inbound (inside a webhook handler)
@client.on_text
def on_text(message):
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
| `user_id` | Business-scoped user id (BSUID) of the sender, or `None` |
| `username` | Sender username, or `None` |
| `group_id` | Group id for group messages, or `None` |
| `phone_number_id` | Business phone number id that received the message |
| `data` | Raw webhook payload (inbound) |
| `image` / `video` / `audio` / `document` / `location` / `interactive` / `reaction` / `sticker` | Parsed payloads when the type matches |
| `parsed` | Typed [`InboundMessage`](Models) view, or `None` for outbound/unparseable messages |

```python
@client.on_message
def on_message(message):
    parsed = message.parsed
    if parsed and parsed.text:
        print(parsed.from_, parsed.text.body)
```

## Username users and groups

Users with a username may have no phone number. Replies go to their BSUID (`user_id`) automatically, and `reply` / `react` never send `to: "None"`. For group messages, replies are addressed to the `group_id` with `recipient_type="group"`. Replies are sent from the business number that received the message (`phone_number_id`), which matters when you run several numbers.

For outbound messages you can pass `recipient=` to `create_message`:

```python
msg = client.create_message(recipient="BSUID_OF_USER", content="Hello")
msg.send(sender="main")
```

## Send text

```python
msg = client.create_message(to="39333…", content="Hello world")
msg.send(sender="main", preview_url=True)
```

## Reply (contextual)

```python
message.reply("Thanks — got your message.")
```

## React

```python
message.react("👍")
```

## Mark as read + typing indicator

```python
# Blue ticks only
message.mark_as_read()

# Blue ticks + typing bubble (~25s or until you reply)
message.mark_as_read(typing=True)

# Same as mark_as_read(typing=True)
message.show_typing()
```

Only use a typing indicator when you will actually reply.

## Errors

If Meta returns an error, these methods raise a typed exception — see [Errors](Errors).

## Async equivalents

`AsyncMessage` has the same methods as coroutines:

```python
async def main():
    msg = client.create_message(to="39333…", content="async hi")
    print(await msg.send(sender="main"))
```

In an async handler: `await message.reply("Hi")`, `await message.mark_as_read(typing=True)`.
