# Webhooks & events

The client can serve a **FastAPI** webhook (requires `pip install "whatsapp-python[server]"`). Call `run()` for a standalone server, or mount `wa.router` in your own app.

## Configure Meta

1. Deploy a publicly reachable HTTPS URL (ngrok, Cloudflare Tunnel, Fly, Heroku, …)
2. In Meta App → WhatsApp → Configuration → Webhooks:
   - Callback URL: `https://your.domain/` (your `webhook_path`)
   - Verify token: the same string you pass as `verify_token`
   - Subscribe to the `messages` field

Reference: [Set up webhooks](https://developers.facebook.com/docs/whatsapp/cloud-api/guides/set-up-webhooks).

## Security first

```python
from whatsapp import WhatsApp

wa = WhatsApp(
    token="EAAB...",
    phone_number_id={"main": "123456789012345"},
    verify_token="a-long-random-string",
    app_secret="YOUR_APP_SECRET",   # or set WHATSAPP_APP_SECRET
)
```

- **Signature verification**: with `app_secret` (or `WHATSAPP_APP_SECRET`), every POST must carry a valid `X-Hub-Signature-256` header, checked in constant time against the raw body. Invalid or missing signature → `403`. Without a secret, a warning is logged and signatures are **not** checked.
- **Verify token**: must be non-empty. The GET handshake compares it in constant time; an empty token never verifies. `hub.mode`, if present, must be `subscribe`.
- **Failed verification** returns `403` (plain text `Verification failed`), not 200.
- **Handler errors** return a generic `500` (`{"success": false, "error": "Internal error"}`); details are only logged, and the message id is released from the dedupe store so Meta's retry can run.
- A body that is not a JSON object returns `400`.

See [Security](Security) for the full checklist.

## Handlers and decorators

Handlers can be sync **or** async. Sync handlers run in a threadpool, so they never block the event loop.

```python
@wa.on_text
def on_text(msg):              # msg is a Message
    msg.reply("Thanks!")

@wa.on_image
async def on_image(msg):       # AsyncWhatsApp: await msg.reply(...)
    print(msg.image)           # dict with id, mime_type, ...

@wa.on_status
def on_status(status):         # status is a StatusUpdate
    if status.failed:
        print(status.id, status.errors)

@wa.on_event
def on_event(payload):         # every event, after the handlers above
    ...

wa.run(host="0.0.0.0", port=8000)
```

| Decorator | Called with | When |
| --- | --- | --- |
| `on_text`, `on_image`, `on_video`, `on_audio`, `on_document`, `on_location`, `on_sticker`, `on_reaction`, `on_interactive` | `Message` | Inbound message of that type |
| `on_message_type("text", "image", ...)` | `Message` | One handler for several types |
| `on_message` | `Message` | Every inbound message (after the type-specific handler) |
| `on_status` | [`StatusUpdate`](Models) | Delivery / read / failed status |
| `on_event` | `Message` for messages; raw payload `dict` for statuses and other changes; challenge / `False` for verification | Catch-all, runs last |
| `on_verification` | challenge `str`, or `False` on failure | Webhook GET handshake |

All decorators also work as plain calls, e.g. `wa.on_message(my_func)`. The order for a message is: type handler → `on_message` → `on_event`.

With `on_message(filters=...)` the first matching filtered handler replaces the type handlers, see [Filters & listeners](Filters-and-listeners). If a handler waits for the user's next message (`wait_for_reply`), create the client with `background_handlers=True` so the webhook answers 200 immediately and Meta does not retry; details in [Filters & listeners](Filters-and-listeners#background_handlers).

### One event per handler call

Meta batches several messages/statuses in one delivery. The library splits each delivery into **one event per message or status**, so a handler always sees a single event, with the usual `entry[0].changes[0].value` payload shape. `on_event` payloads are one-event payloads too.

## Mounting in an existing FastAPI app

```python
from fastapi import FastAPI
from whatsapp import WhatsApp

wa = WhatsApp(
    token="EAAB...",
    phone_number_id={"main": "123456789012345"},
    verify_token="a-long-random-string",
    app_secret="YOUR_APP_SECRET",
    webhook_path="/whatsapp/webhook",
)

app = FastAPI()
app.include_router(wa.router)
```

- `wa.router`: an `APIRouter` with `GET` (verification) and `POST` (events) on `webhook_path`.
- `wa.app`: a ready-made `FastAPI` app containing that router.
- `wa.run(host="localhost", port=5000, **uvicorn_options)`: serves `wa.app` with uvicorn.
- `webhook_path` defaults to `/`.

## De-duplication

Meta retries a delivery when it does not get a fast 2xx, so the same message can arrive twice. By default message ids are remembered in memory (`dedupe=True`, `dedupe_size=2048`) and duplicates are skipped. Disable with `dedupe=False`.

To share state across workers/processes (5.1.0), use the Redis stores in `whatsapp.dedupe`. They take **your own** Redis client (the `redis` package is not a hard dependency: `pip install "whatsapp-python[redis]"`, see [Installation](Installation)).

```python
import redis
from whatsapp import WhatsApp
from whatsapp.dedupe import RedisDedupe

wa = WhatsApp(
    token="YOUR_TOKEN",
    phone_number_id={"main": "YOUR_PHONE_NUMBER_ID"},
    verify_token="a-long-random-string",
    dedupe_store=RedisDedupe(redis.Redis.from_url("redis://localhost:6379/0"), ttl=86400),
)
```

For a `redis.asyncio` client use `AsyncRedisDedupe`:

```python
import redis.asyncio as aredis
from whatsapp.dedupe import AsyncRedisDedupe

store = AsyncRedisDedupe(aredis.Redis.from_url("redis://localhost:6379/0"))
```

- Both classes take `client`, and keyword-only `prefix` (default `"whatsapp:dedupe:"`) and `ttl` in seconds (default `86400`). `begin` uses `SET key 1 NX EX ttl`.
- **Fail open**: if Redis raises, `begin` treats the message as new (returns `True`) and only a warning is logged; a failing `discard` is also only logged. A Redis outage therefore never drops messages, but duplicates may be handled during it.
- The webhook accepts stores whose `begin` / `discard` are sync **or** async.
- `MemoryDedupe` (the default in-memory store) is importable from `whatsapp.dedupe` too.

You can also write your own store with two methods, `begin(key) -> bool` (`True` the first time, `False` if already seen) and `discard(key)` (called when handling failed, so a retry can run). A working example is `examples/redis_dedupe.py` in the repository.

Other-field events (template status, quality updates) are not de-duplicated because they have no stable id.

## Verification handler

```python
@wa.on_verification
def on_verification(challenge):
    # challenge is a str on success, False on failure
    print("verified" if challenge else "verification failed")
```

Listening is optional — you can send with the client without running a webhook.
