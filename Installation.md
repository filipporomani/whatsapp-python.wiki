# Installation

## Install

**Stable (PyPI):**

```bash
pip install -U whatsapp-python
```

With the webhook server:

```bash
pip install -U "whatsapp-python[server]"
```

**From source (GitHub `main`):**

```bash
git clone https://github.com/filipporomani/whatsapp-python.git
cd whatsapp-python
pip install ".[server]"
```

Requires **Python 3.10+**.

## Extras

| Extra | Installs | Needed for |
| --- | --- | --- |
| `server` | `fastapi`, `uvicorn` | `wa.router`, `wa.app`, `wa.run()` |
| `dotenv` | `python-dotenv` | loading `.env` files in the examples |
| `redis` | `redis` | `RedisDedupe` / `AsyncRedisDedupe` in `whatsapp.dedupe` |
| `flows` | `cryptography>=42` | [Flow endpoints](Flow-endpoints) (`whatsapp.flows_endpoint`) |
| `lint` | `ruff`, `mypy`, `types-requests` | development |
| `test` | `pytest`, `pytest-cov`, `httpx`, `fastapi`, `uvicorn`, `cryptography>=42` | running the test suite |
| `all` | `fastapi`, `uvicorn`, `python-dotenv`, `cryptography>=42` | server + dotenv + flows (does not include `redis`) |

The `redis` extra only installs the client library: install it with `pip install -U "whatsapp-python[redis]"` and pass your own client to a store from `whatsapp.dedupe` (see [Webhooks](Webhooks#de-duplication)).

Without the `server` extra, accessing `wa.router` / `wa.app` / `wa.run()` raises an `ImportError` telling you to install it. Sending messages never needs it.

## Get Meta credentials

1. Open the [Meta App Dashboard](https://developers.facebook.com/apps/) → **Create App**
2. Choose use case **Connect with customers through WhatsApp**
3. In the app, open **WhatsApp → API Setup**
4. Copy:
   - **Access token** → used as `token`
   - **Phone number ID** (long numeric ID, not the `+…` display number)
   - **App secret** (App settings → Basic) → `app_secret`, for webhook signatures
   - **WhatsApp Business Account ID** → `business_account_id`, only for templates/profile management
5. Add your personal WhatsApp number under **To** and send a test message once so Meta allows it

For longer-lived tokens, create a [System User](https://business.facebook.com/settings/system-users) token with `whatsapp_business_messaging` and `whatsapp_business_management`.

> Temporary dashboard tokens expire quickly (~24h). Prefer a system-user token for anything beyond a quick smoke test. Keep tokens in environment variables, never in source control — see [Security](Security).

## Authenticate

`phone_number_id` **must** be a non-empty `dict` (friendly key → phone number ID):

```python
from whatsapp import WhatsApp

messenger = WhatsApp(
    token="EAAB...",
    phone_number_id={
        "main": "123456789012345",
        "support": "987654321098765",
    },
)
```

All constructor arguments and defaults are listed in [Client](Client).

When sending, pass `sender="main"` (or whatever key you defined). If omitted, the **first** entry in the dict is used.

## Logging

The package logs to the `whatsapp` logger (not the root logger).

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s",
)
```

Disable library logging with `logger=False`; enable debug logs with `debug=True`. HTTP response **bodies are not logged**.

## Graph API version

The client uses `v27.0` by default. Pin another version explicitly (`"v27.0"`, `"27.0"` and `27.0` are all normalised to `v27.0`; invalid values raise `ValueError`), or opt into discovery of the latest one:

```python
WhatsApp(token=..., phone_number_id={...}, version="v27.0")
WhatsApp(token=..., phone_number_id={...}, version="latest")
```
