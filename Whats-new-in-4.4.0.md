# What's new in 4.4.0

Library release aligned with Meta WhatsApp Cloud API / Graph API **v27.0**.

## Features

- **Typing indicators** — `message.mark_as_read(typing=True)` / `message.show_typing()`
- **CTA URL buttons** — `client.send_cta_url(...)`
- **Location requests** — `client.send_location_request(...)`
- **Voice notes** — `client.send_audio(..., voice=True)` (Ogg/OPUS)
- **Document filenames** — `client.send_document(..., filename="…")`
- **Reaction parsing** — `get_reaction` / `message.reaction`
- **Safer Graph version discovery** — multi-URL scrape + `v27.0` fallback (#66)
- **Newer error codes** mapped in `whatsapp.errors`

## Fixes / packaging

- Stop logging Cloud API / webhook JSON bodies (CodeQL / PII)
- Explicit `requests` dependency; remove invalid `asyncio` PyPI package
- `AsyncWhatsApp` reuses sync init; webhooks create the correct message class
- Template payloads omit empty `components`
- Mock pytest suite under `tests/`; live smokes in `tests/manual/`

## Docs refactor

This wiki was rewritten for 4.4.0: clearer navigation (`_Sidebar`), consolidated media/interactive pages, and coverage of the new APIs. Historical [v1.1.2](v1.1.2) docs remain for old integrations.

```bash
pip install -U whatsapp-python==4.4.0
```
