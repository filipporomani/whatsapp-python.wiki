# Errors

Graph API failures are mapped to typed exceptions in `whatsapp.errors`. Both the sync and async clients **raise**; there is nothing to inspect afterwards.

```python
from whatsapp.errors import InvalidParameterException

try:
    client.send_reply_button({"type": "button"}, "39333…", sender="main")
except InvalidParameterException as e:
    print(e.args[0])          # details dict, see below
except Exception as e:
    print("other error", e)
```

Async is identical, just `await` the call inside `try`.

## `Handle` always raises

`whatsapp.errors.Handle(data)` is called by the library with the error body. It **always raises**:

- a known Graph API error code → the matching typed exception
- codes 200–299 → `ForbiddenException`
- any other `error.code` → `Handler`
- a body that does not look like a Graph error (e.g. an HTML page from a proxy) → `Handler` with `{"error": "Unexpected response from the Graph API", "code": None, "raw": <body>}`

## Exception details

Typed exceptions carry one argument, a dict:

| Key | Meaning |
| --- | --- |
| `error` | Meta's `message` |
| `code` | Graph API error code |
| `subcode` | `error_subcode` (when sent) |
| `user_title` | `error_user_title` (when sent) |
| `user_message` | `error_user_msg` (when sent) |
| `fbtrace_id` | Trace id to quote to Meta support (when sent) |

`subcode`, `user_title`, `user_message` and `fbtrace_id` appear only when Meta provides them; `user_message` is often far more useful than the generic "Invalid parameter". `Handler` exposes the same dict as `e.error`.

```python
try:
    client.send_template("hello_world", "39333…", sender="main")
except Exception as e:
    details = e.args[0] if e.args else getattr(e, "error", None)
    print(details)
```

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

See Meta's [error codes](https://developers.facebook.com/documentation/business-messaging/whatsapp/support/error-codes) for the full list.

## Throttling

HTTP 429 and 503 are retried automatically (`max_retries`, default 2, backoff honours `Retry-After`) before an error is raised. 500/502/504 are **not** retried, because the message may already have been accepted.

## Webhook handler errors

Exceptions inside your webhook handlers are logged and answered with a generic `500 Internal error` — see [Webhooks](Webhooks).
