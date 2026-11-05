# Installation

## Install

**Stable (PyPI):**

```bash
pip install -U whatsapp-python
```

**From source (GitHub `main`):**

```bash
git clone https://github.com/filipporomani/whatsapp-python.git
cd whatsapp-python
pip install .
```

Requires **Python 3.10+**.

## Get Meta credentials

1. Open the [Meta App Dashboard](https://developers.facebook.com/apps/) → **Create App**
2. Choose use case **Connect with customers through WhatsApp**
3. In the app, open **WhatsApp → API Setup**
4. Copy:
   - **Access token** → used as `token`
   - **Phone number ID** (long numeric ID, not the `+…` display number)
5. Add your personal WhatsApp number under **To** and send a test message once so Meta allows it

For longer-lived tokens, create a [System User](https://business.facebook.com/settings/system-users) token with `whatsapp_business_messaging` and `whatsapp_business_management`.

> Temporary dashboard tokens expire quickly (~24h). Prefer a system-user token for anything beyond a quick smoke test.

## Authenticate

`phone_number_id` **must** be a `dict` (friendly key → phone number ID):

```python
from whatsapp import WhatsApp

messenger = WhatsApp(
    token="EAAB...",
    phone_number_id={
        "main": "123456789012345",
        "support": "987654321098765",
    },
    logger=True,
    update_check=True,
    debug=False,
    version="latest",  # or pin e.g. "v27.0"
    verify_token="my-webhook-verify-secret",  # only needed for webhooks
)
```

| Argument | Default | Meaning |
| --- | --- | --- |
| `token` | required | Cloud API access token |
| `phone_number_id` | required `dict` | Map of sender keys → phone number IDs |
| `logger` | `True` | Enable info/error logging |
| `debug` | `True` | Enable debug logging |
| `update_check` | `True` | Check PyPI for newer package versions |
| `version` | `"latest"` | Graph API version (`"latest"` or `"v27.0"`) |
| `verify_token` | `""` | Shared secret for webhook challenge |

When sending, pass `sender="main"` (or whatever key you defined). If omitted, the **first** entry in the dict is used.

## Logging

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s",
)
```

Disable library logging with `logger=False`. From 4.4.0, HTTP response **bodies are not logged** (status codes only) to avoid leaking phone numbers / message content.

## Graph API version

With `version="latest"`, the client discovers the current Graph API version from Meta’s public changelog and falls back to `v27.0` if discovery fails. Pin a version for reproducible deployments:

```python
WhatsApp(token=..., phone_number_id={...}, version="v27.0", update_check=False)
```
