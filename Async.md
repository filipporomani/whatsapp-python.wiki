# Async

Use `AsyncWhatsApp` + `AsyncMessage` for non-blocking Cloud API calls built on `aiohttp`. Every send/management/media method is a **coroutine**: `await` it and you get the response `dict` back. (Earlier versions returned a `Future`; that is gone.)

```python
import asyncio
from whatsapp import AsyncWhatsApp

async def main():
    async with AsyncWhatsApp(
        token="EAAB...",
        phone_number_id={"main": "123456789012345"},
    ) as client:
        msg = client.create_message(to="39333…", content="Hello async")
        print(await msg.send(sender="main"))

asyncio.run(main())
```

## Important behavior

1. `await` returns the result directly — no polling, no `fut.done()`.
2. `create_message` is sync: it does not hit the network.
3. Errors are raised as typed exceptions, exactly like the sync client — see [Errors](Errors). No manual `handle(...)` step.
4. One `aiohttp` session is shared by the client and reused across calls. Close it with `await client.aclose()` or `async with`.
5. The session uses `trust_env=True`, so `HTTP_PROXY` / `HTTPS_PROXY` / `NO_PROXY` and netrc are honoured.
6. `timeout` (default 30 s total per request) and `max_retries` (default 2, on HTTP 429/503, honouring `Retry-After`) apply as in the sync client.
7. Webhook handlers may be sync or async for both clients ([Webhooks](Webhooks)).

## Cleanup

```python
client = AsyncWhatsApp(token="…", phone_number_id={"main": "…"})
try:
    await client.create_message(to="39333…", content="Hi").send(sender="main")
finally:
    await client.aclose()
```

## Parallel sends

```python
async def blast(texts):
    results = await asyncio.gather(*(
        client.create_message(to="39333…", content=t).send(sender="main")
        for t in texts
    ))
    return results
```

Respect Meta rate limits (a throttled request is retried up to `max_retries` times, then raises).

## Feature parity

All sync helpers exist on `AsyncWhatsApp` (`send_image`, `send_cta_url`, `upload_media`, `list_templates`, `get_business_profile`, …); just `await` them.
