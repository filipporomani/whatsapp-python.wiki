# Flow endpoints

Since 5.3.0. A Flow that exchanges data with your server (`data_exchange`) sends **encrypted** requests to an endpoint you host. `FlowEndpoint` (in `whatsapp.flows_endpoint`) decrypts them, checks signatures, calls your handler and encrypts the answer.

> **Tested with simulated Meta requests, not against Meta itself.** The cryptography is tested against requests built as Meta's docs describe, including over a real local server. No real Meta request has reached a `FlowEndpoint`, and `set_business_public_key` was not run live. See [What's new in 5.3.0](Whats-new-in-5.3.0).

## Install

Needs the `flows` extra (`cryptography>=42`); add `server` for the FastAPI router. `import whatsapp` never needs `cryptography`; using the endpoint without it raises an `ImportError` with the install hint.

```bash
pip install -U "whatsapp-python[flows,server]"
```

## Keys

```python
from whatsapp.flows_endpoint import generate_key_pair

private_pem, public_pem = generate_key_pair()                       # 2048-bit RSA
private_pem, public_pem = generate_key_pair(passphrase="change-me")  # private key encrypted
```

`generate_key_pair(key_size=2048, passphrase=None)` returns `(private_pem, public_pem)`; the private key is PKCS8. Keep the private key secret and upload only the public one:

```python
wa.set_business_public_key(public_pem)        # optional phone_number_id=...
info = wa.get_business_public_key()           # key and signature status
```

- `set_business_public_key(public_key_pem, phone_number_id=None)` **replaces the key registered for the number**. Only a PEM `PUBLIC KEY` is accepted: anything mentioning `PRIVATE KEY`, or not a valid PEM block, raises `ValueError` before any request is made. Meta signs the key on upload.
- `get_business_public_key(phone_number_id=None)` reads the registered key and its signature status (the live API returned the `business_public_key` and `business_public_key_signature_status` fields). `phone_number_id` must be numeric.
- Both exist on `WhatsApp` and `AsyncWhatsApp` (`await` them on the async client).

## FlowEndpoint

```python
FlowEndpoint(private_key, passphrase=None, *, app_secret=None,
             verify_flow_token=None, require_flow_token_signature=False)
```

| Option | Meaning |
| --- | --- |
| `private_key` | PEM text, PEM bytes, or a `pathlib.Path` to a PEM file. Must be an RSA key, otherwise `ValueError` (also for a wrong PEM or passphrase) |
| `passphrase` | Passphrase of an encrypted private key |
| `app_secret` | Enables `X-Hub-Signature-256` validation (HTTP 432 on failure) and `flow_token_signature` checks |
| `verify_flow_token` | `fn(flow_token)`, sync or async; a falsy result answers HTTP 427 |
| `require_flow_token_signature` | If `True`, a request without a (valid) `flow_token_signature` is rejected with 432. If `False` an absent signature is accepted |

### Handlers

Handlers take a `FlowRequest` and return a dict (use `next_screen` / `complete`). They can be sync (run in a thread pool) or async.

| Decorator | Used for |
| --- | --- |
| `@ep.on_init` | `INIT` requests |
| `@ep.on_back` | `BACK` requests. Without it, BACK falls back to the `on_data_exchange` handlers (screen-scoped first, then unscoped) |
| `@ep.on_data_exchange` | Fallback for any screen |
| `@ep.on_data_exchange(screen="X")` | Only for screen `X` (takes precedence over the fallback) |
| `@ep.on_error` | Error notifications; the endpoint acknowledges them automatically |

A handler that returns something other than a `dict`, or no handler for the action, produces a generic 500.

`FlowRequest` fields: `action`, `screen`, `data` (dict), `flow_token`, `version`, `raw` (the full decrypted payload). Its `repr` shows only `action` and `screen`, never the data or token.

### Responses

```python
from whatsapp.flows_endpoint import complete, next_screen

next_screen("SCREEN_ID", {"key": "value"})                      # render a screen with data
next_screen("SCREEN_ID", error_message="Please enter a name")   # adds data.error_message
complete(req.flow_token, name="Ada")                            # screen "SUCCESS"; params go to the completion message
```

`complete(flow_token, **params)` closes the Flow; `flow_token` and the params are returned in `extension_message_response.params`.

### Status codes

| Code | When |
| --- | --- |
| 200 | Encrypted answer (`text/plain`, base64) |
| 421 | The request could not be decrypted |
| 432 | Bad `X-Hub-Signature-256` or invalid `flow_token_signature` |
| 427 | Invalid Flow token: raise `FlowTokenInvalid("message")` from a handler, or `verify_flow_token` returned falsy. Body: `{"error_msg": message}` |
| 400 | The body is not a JSON object |
| 500 | Handler failure, no handler, a non-dict result, or an encryption failure (generic, empty body) |

### Health check and error notifications

- A `ping` request is answered automatically with `{"data": {"status": "active"}}`.
- A request whose decrypted `data` holds exactly `error` and `error_message` is treated as an error notification: your `on_error` handler (if any) is called and the endpoint answers `{"data": {"acknowledged": true}}`. A failing `on_error` handler is logged without content and still acknowledged.

### `flow_token_signature`

With `app_secret` set, a `flow_token_signature` in the payload is verified as an HS256 JWT signed with the app secret, and its `flow_token` claim must equal the payload's `flow_token`. Without `app_secret` the check is skipped unless `require_flow_token_signature=True`, in which case requests are rejected.

## Security properties

- Requests are decrypted with RSA-OAEP (SHA-256) and AES-128-GCM; responses are AES-128-GCM with the bit-flipped request IV.
- Signature comparisons are constant-time.
- Decrypted payloads, Flow tokens and keys are never logged; failures log only the exception type or a fixed message. Handler failures return a generic 500.
- Set `app_secret` in production so unsigned requests are rejected.

## Mounting with FastAPI

`ep.router(path="/flow")` returns a FastAPI router with `POST {path}` (needs the `server` extra):

```python
app.include_router(endpoint.router("/flow"))
```

You can also call `await ep.handle(raw_body, headers)` yourself: it returns `(status_code, body_text, content_type)`.

## Example

From `examples/flow_endpoint.py` (all values are placeholders):

```python
"""WhatsApp Flows endpoint: key generation, public-key upload, FastAPI mount.

    pip install "whatsapp-python[flows,server]"
    python examples/flow_endpoint.py keys      # once: writes private.pem / public.pem
    python examples/flow_endpoint.py upload    # once: uploads public.pem to Meta
    uvicorn examples.flow_endpoint:app          # serves POST /flow
"""

import sys
from pathlib import Path

from fastapi import FastAPI

from whatsapp import WhatsApp
from whatsapp.flows_endpoint import (
    FlowEndpoint,
    FlowRequest,
    complete,
    generate_key_pair,
    next_screen,
)

PRIVATE_KEY = Path("private.pem")
PUBLIC_KEY = Path("public.pem")
PASSPHRASE = "change-me"

wa = WhatsApp(token="YOUR_TOKEN", phone_number_id={"main": "YOUR_PHONE_NUMBER_ID"})  # placeholders

endpoint = FlowEndpoint(
    PRIVATE_KEY if PRIVATE_KEY.exists() else generate_key_pair()[0],  # demo fallback only
    PASSPHRASE if PRIVATE_KEY.exists() else None,
    app_secret="YOUR_APP_SECRET",  # validates X-Hub-Signature-256 and flow_token_signature
)


@endpoint.on_init
def init(req: FlowRequest):
    return next_screen("WELCOME", {"greeting": "Hello!"})


@endpoint.on_data_exchange
async def exchange(req: FlowRequest):
    name = req.data.get("name")
    if not name:
        return next_screen(req.screen or "WELCOME", error_message="Please enter your name")
    return complete(req.flow_token, name=name)


app = FastAPI()
app.include_router(endpoint.router("/flow"))


if __name__ == "__main__":
    if sys.argv[1:] == ["keys"]:
        private, public = generate_key_pair(passphrase=PASSPHRASE)
        PRIVATE_KEY.write_text(private)
        PUBLIC_KEY.write_text(public)
        print("Keep private.pem secret; upload public.pem with the 'upload' command.")
    elif sys.argv[1:] == ["upload"]:
        print(wa.set_business_public_key(PUBLIC_KEY.read_text()))
    else:
        print(__doc__)
```

To design the Flow JSON that talks to this endpoint see [Flow builder](Flow-builder) (`DataExchange` action, `routing_model`) and [Flows management](Flows-management) (`endpoint_uri`).
