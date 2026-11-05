# whatsapp-python wiki

Unofficial Python wrapper for the [WhatsApp Cloud API](https://developers.facebook.com/docs/whatsapp/cloud-api/).

**Current version:** `4.4.0` · **Graph API:** `v27.0` (auto-discovered, with safe fallback)

```bash
pip install -U whatsapp-python==4.4.0
```

## Documentation map

| Section | What it covers |
| --- | --- |
| [Installation](Installation) | pip / source install, Meta credentials |
| [Quickstart](Quickstart) | Send your first message in < 20 lines |
| [Client](Client) | `WhatsApp` / `AsyncWhatsApp` options |
| [Message](Message) | `Message` object: send, reply, react, typing |
| [Media](Media) | Images, video, audio/voice, documents, upload |
| [Interactive](Interactive) | Lists, reply buttons, CTA URL |
| [Location](Location) | Share location + request location |
| [Templates](Templates) | Template messages |
| [Webhooks](Webhooks) | Built-in FastAPI webhook + event handlers |
| [Async](Async) | Async client patterns |
| [Errors](Errors) | Typed Graph API errors |
| [What's new](Whats-new-in-4.4.0) | 4.4.0 changelog for docs readers |

## Sync vs async

| | Sync | Async |
| --- | --- | --- |
| Client | `WhatsApp` | `AsyncWhatsApp` |
| Message | `Message` | `AsyncMessage` |
| HTTP | `requests` (blocking) | `aiohttp` (returns a `Future`) |
| Errors | raised / handled in method | inspect with `app.handle(result)` |

Most pages show the **sync** API. For async, `await` the method and wait for the returned future — see [Async](Async).

## 24-hour messaging window

Outside an open customer-service window you can only send **template** messages. After the user messages you (or replies to a template), you have ~24 hours to send free-form messages.

## Links

- Repo: https://github.com/filipporomani/whatsapp-python
- PyPI: https://pypi.org/project/whatsapp-python/
- Meta docs: https://developers.facebook.com/docs/whatsapp/cloud-api/
