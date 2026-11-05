# Errors

Graph API failures are mapped to typed exceptions in `whatsapp.errors`.

## Sync (`WhatsApp`)

Most sync helpers raise (via `Handle`) when Meta returns an error payload:

```python
from whatsapp.errors import InvalidParameterException

try:
    client.send_reply_button({"type": "button"}, "39333…", sender="main")
except InvalidParameterException as e:
    print(e)
except Exception as e:
    print("other error", e)
```

## Async (`AsyncWhatsApp`)

Wait for the future, then run the result through `handle`:

```python
import asyncio

fut = await client.send_button({"header": "broken"}, "39333…", sender="main")
while not fut.done():
    await asyncio.sleep(0.05)

try:
    client.handle(fut.result())
except Exception as e:
    print(e)
```

`handle` raises when `data` contains `error.code`; it returns `None` for successful payloads without an error object.

## Common codes

| Code | Exception | Typical cause |
| --- | --- | --- |
| `100` | `InvalidParameterException` | Bad / missing fields |
| `190` | `ExpiredTokenException` | Refresh your token |
| `130429` | `AppRateLimitException` | Throughput limit |
| `131047` | `ChatExpiredException` | Send a template (24h window) |
| `131026` | `DeliveryFailureException` | Number not on WhatsApp / TOS |
| `131037` | `DisplayNameApprovalException` | 555 test number needs display name |
| `131050` | `MarketingOptOutException` | User opted out of marketing |

See Meta’s [error codes](https://developers.facebook.com/documentation/business-messaging/whatsapp/support/error-codes) for the full list. 4.4.0 adds mappings for newer codes including `131037`, `131050`, `131055`, `131063`, `131064`, `130403`, `132018`, `134011`, `134100`–`134102`.
