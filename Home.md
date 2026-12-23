# whatsapp-python wiki

Unofficial Python wrapper for the [WhatsApp Cloud API](https://developers.facebook.com/docs/whatsapp/cloud-api/).

**Current version:** `5.3.0` · **Graph API:** `v27.0` (pinned by default; `version="latest"` opts into discovery)

```bash
pip install -U "whatsapp-python[server]"
```

The `server` extra (FastAPI + uvicorn) is only needed for the webhook server. See [Installation](Installation) for all extras and [What's new in 5.3.0](Whats-new-in-5.3.0) if you are upgrading. Since 5.1.0 the project is licensed under Apache-2.0.

## Documentation map

| Section | What it covers |
| --- | --- |
| [Installation](Installation) | pip extras, source install, Meta credentials |
| [Quickstart](Quickstart) | Send your first message in < 20 lines |
| [What's new in 5.3.0](Whats-new-in-5.3.0) | Flow JSON builder, encrypted Flow endpoints, business public key, `retry_backoff` option, `version` normalisation |
| [What's new in 5.2.0](Whats-new-in-5.2.0) | Filters, conversation listeners, `background_handlers`, Flows management |
| [What's new in 5.1.0](Whats-new-in-5.1.0) | Apache-2.0 license, Redis dedupe, BSUID/username users, audit fixes |
| [What's new in 5.0.0](Whats-new-in-5.0.0) | Breaking changes and upgrade checklist |
| [Client](Client) | `WhatsApp` / `AsyncWhatsApp` constructor, `close()`, context managers |
| [Message](Message) | `Message` object: send, reply, react, typing, `parsed` |
| [Media](Media) | Images, video, audio/voice, documents, upload/download |
| [Interactive](Interactive) | Lists, reply buttons, CTA URL |
| [Location](Location) | Share location + request location |
| [Templates](Templates) | Send, list, create, delete templates; business profile |
| [Webhooks](Webhooks) | Signature check, decorators, router, dedupe (memory and Redis) |
| [Parsing](Parsing) | `get_*` helpers (incl. BSUID/username) and typed parsers |
| [Models](Models) | Typed views: `InboundMessage`, `StatusUpdate`, `SendResult`, ... |
| [Filters & listeners](Filters-and-listeners) | `on_message(filters=...)`, `listen` / `wait_for_reply`, `background_handlers` |
| [Flows management](Flows-management) | Create, validate, preview, publish and delete WhatsApp Flows |
| [Flow builder](Flow-builder) | Build and validate Flow JSON in Python |
| [Flow endpoints](Flow-endpoints) | Encrypted data-exchange endpoint, public key upload |
| [Async](Async) | Async client patterns |
| [Errors](Errors) | Typed Graph API exceptions |
| [Security](Security) | Webhook hardening, token handling, logging |
| [What's new in 4.4.0](Whats-new-in-4.4.0) | Older release |

## Sync vs async

| | Sync | Async |
| --- | --- | --- |
| Client | `WhatsApp` | `AsyncWhatsApp` |
| Message | `Message` | `AsyncMessage` |
| HTTP | `requests` (blocking) | `aiohttp` (coroutines, one shared session) |
| Result | `dict` | `await` the call to get the `dict` (not a future) |
| Errors | typed exception raised | typed exception raised |
| Cleanup | `close()` / `with` | `await aclose()` / `async with` |

Most pages show the **sync** API. For async, `await` the same method — see [Async](Async).

## 24-hour messaging window

Outside an open customer-service window you can only send **template** messages. After the user messages you (or replies to a template), you have ~24 hours to send free-form messages.

## Links

- Repo: https://github.com/filipporomani/whatsapp-python
- PyPI: https://pypi.org/project/whatsapp-python/
- Meta docs: https://developers.facebook.com/docs/whatsapp/cloud-api/
