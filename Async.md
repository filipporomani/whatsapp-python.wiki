# Async

Use `AsyncWhatsApp` + `AsyncMessage` when you want non-blocking Cloud API calls.

```python
import asyncio
from whatsapp import AsyncWhatsApp

client = AsyncWhatsApp(
    token="EAAB...",
    phone_number_id={"main": "123456789012345"},
    update_check=False,
    version="v27.0",
)

msg = client.create_message(to="39333…", content="Hello async")

async def main():
    # First await schedules the HTTP call and returns a Future
    fut = await msg.send(sender="main")

    while not fut.done():
        await asyncio.sleep(0.05)

    print(fut.result())

asyncio.run(main())
```

## Important behavior

1. Async send helpers **return a Future**, they do not return the JSON body directly.
2. Always wait until `fut.done()` (or `await fut` if you hold the future) before reading `.result()`.
3. Creating a message (`create_message`) is sync — it does not hit the network.
4. Webhook handlers stay `async def` for both clients.

## Parallel sends

You can schedule several calls, but respect Meta rate limits and ordering needs:

```python
async def blast(texts):
    futures = []
    for text in texts:
        m = client.create_message(to="39333…", content=text)
        futures.append(await m.send(sender="main"))
    for fut in futures:
        while not fut.done():
            await asyncio.sleep(0.05)
        print(fut.result())
```

## Errors

Because the HTTP call finishes later, parse errors with `client.handle(fut.result())` — see [Errors](Errors).

## Feature parity

All sync sending helpers exist on `AsyncWhatsApp` (`send_image`, `send_cta_url`, `send_location_request`, `upload_media`, …). Docs examples use the sync names; prefix with `await` and wait for the future when using async.
