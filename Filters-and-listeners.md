# Filters & listeners

Since 5.2.0. Filters choose which handler runs; listeners let a handler wait for the same user's next message, so a conversation reads top to bottom.

## Filters

```python
from whatsapp import filters

@wa.on_message(filters=filters.text & filters.startswith("/start"))
def start(msg):
    msg.reply("Hello!")
```

A filter is a predicate over a `Message`. Predicates never raise: any error counts as "no match".

| Filter | Matches |
| --- | --- |
| `text` | Text messages |
| `image`, `video`, `audio`, `document`, `sticker`, `location`, `reaction`, `interactive` | Messages of that type |
| `button_reply` | Interactive messages whose `interactive.type` is `button_reply` or `list_reply` |
| `group` | Messages with a `group_id` |
| `type_(*types)` | Messages whose type is any of `types` |
| `regex(pattern, flags=0)` | `re.search` on the text body, or on the title / id of an interactive reply |
| `contains(text, ignore_case=True)` | Text body or interactive reply title/id contains `text` |
| `startswith(text, ignore_case=True)` | Same, starts with `text` |
| `equals(text, ignore_case=True)` | Same, equals `text` |
| `sender(*ids)` | Sender phone number or BSUID in `ids` |
| `callback_data(*ids)` | The id of an interactive button/list reply is in `ids` |

## Combinators

Filters combine with `&` (and), `|` (or) and `~` (not). A plain function `msg -> bool` can be on either side of an operator.

```python
yes_no = filters.text & (filters.equals("yes") | filters.equals("no"))
not_from_groups = ~filters.group
```

## `on_message(filters=...)`

`on_message(handler=None, *, filters=None)`:

- Without `filters` it sets the general message handler, as before.
- With `filters` the handler is added to an ordered list. For each message the **first** filtered handler that matches runs **instead of** the type handlers (`on_text`, ...) and the general `on_message` handler.
- If no filtered handler matches, the usual handlers run (type handler, then `on_message`).
- `on_event` (`other_handler`) still runs after either path.

## Listeners

`wa.listen(sender=None, *, filters=None, timeout=60.0, phone_number_id=None)` waits for the next message from `sender` that matches `filters`. `sender` can be a phone number, a BSUID or a `Message`; `None` matches any user. `msg.wait_for_reply(filters=None, timeout=60.0)` is the shortcut for the user of `msg` (on the same receiving number).

| | `WhatsApp` | `AsyncWhatsApp` |
| --- | --- | --- |
| `listen` / `wait_for_reply` | Blocks the calling thread (fine: sync handlers run in a thread pool) | Coroutine, use `await` |
| Returns | The next `Message` | The next `AsyncMessage` |

If several listeners match a message, the oldest one wins.

- `ListenerTimeout` (a `TimeoutError`) is raised when no matching message arrives before `timeout`.
- `ListenerCancelled` is raised when the listener was cancelled.
- `wa.cancel_listeners(sender=None)` cancels the pending listeners of `sender` (all of them when `None`) and returns how many were cancelled.

Both exceptions are importable from `whatsapp`.

### Keying: phone number or BSUID

A listener is keyed by the sender's phone number or BSUID, whichever the message carries, so it also works for users who adopted a username.

### `listener_consume`

By default (`listener_consume=True`) a message that resolves a listener is **not** passed to the regular handlers. Create the client with `listener_consume=False` to run them as well.

### `background_handlers`

A handler that waits holds Meta's webhook request open, and Meta retries a delivery after about 20 seconds. Create the client with `background_handlers=True`: the webhook answers 200 immediately and the handlers run as background tasks. Errors are logged without message content and the dedupe key is released so a retry can reprocess the event. The default (`False`) is unchanged.

### Shutdown

With `wa.app` / `wa.run()`, pending listeners and background tasks are cancelled when the app shuts down. If you mount `wa.router` in your own FastAPI app (see [Webhooks](Webhooks)), they are **not** cancelled: call `wa.listeners.cancel()` on shutdown yourself.

## Full example

A multi-step order conversation (also in `examples/conversation_listener.py`):

```python
import logging

from whatsapp import AsyncWhatsApp, ListenerTimeout, filters

logging.basicConfig(level=logging.INFO)

wa = AsyncWhatsApp(
    token="YOUR_ACCESS_TOKEN",
    phone_number_id={"main": "YOUR_PHONE_NUMBER_ID"},
    verify_token="YOUR_VERIFY_TOKEN",
    app_secret="YOUR_APP_SECRET",
    # Return 200 to Meta right away while the handler waits for the user.
    background_handlers=True,
)


@wa.on_message(filters=filters.text & filters.startswith("/order"))
async def order(msg):
    await msg.reply("What would you like? (pizza / pasta)")
    try:
        choice = await msg.wait_for_reply(
            filters=filters.text & (filters.equals("pizza") | filters.equals("pasta")),
            timeout=120,
        )
        await choice.reply("How many?")
        qty = await choice.wait_for_reply(filters=filters.regex(r"^\d+$"), timeout=120)
        await qty.reply("Order received, thanks!")
    except ListenerTimeout:
        await msg.reply("Timed out, send /order to start again.")


@wa.on_message
async def fallback(msg):
    await msg.reply("Send /order to start an order.")


if __name__ == "__main__":
    wa.run(port=5000)
```

See also [Webhooks](Webhooks), [Client](Client) and [Message](Message).
