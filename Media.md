# Media

Send images, videos, audio/voice notes, documents, and stickers.  
`link=True` (default) means the first argument is a **public URL**.  
`link=False` means it is an **uploaded media id**.

## Upload local files

```python
uploaded = client.upload_media("/path/to/file.jpg", sender="main")
media_id = uploaded["id"]
```

Then:

```python
client.send_image(media_id, "39333…", link=False, caption="Photo", sender="main")
```

Other helpers: `query_media_url(media_id)`, `download_media(url, mime_type, file_path="temp")`, `delete_media(media_id)`.

## Download inbound media

```python
@client.on_image
def on_image(message):
    url = client.query_media_url(message.image["id"])
    path = client.download_media(url, message.image["mime_type"], file_path="downloads/photo")
    print(path)   # e.g. downloads/photo.jpeg
```

- `download_media` only accepts **https URLs on Meta-owned hosts** (`facebook.com`, `fbcdn.net`, `whatsapp.net`, `whatsapp.com`, `fbsbx.com`). Anything else raises `ValueError` and the access token is never sent.
- Don't put an extension in `file_path`: it is derived from the MIME type (e.g. `audio/ogg; codecs=opus` → `.ogg`) and sanitised; unknown types fall back to `.bin`.
- `upload_media` raises `FileNotFoundError` if the path is not a file. Errors from Meta raise typed exceptions ([Errors](Errors)).
- On `AsyncWhatsApp`, `await` each of these calls.

## Image

```python
client.send_image(
    "https://example.com/photo.jpg",
    recipient_id="39333…",
    caption="Optional caption",
    sender="main",
)
```

## Video

```python
client.send_video(
    "https://example.com/clip.mp4",
    recipient_id="39333…",
    caption="Optional caption",
    sender="main",
)
```

## Audio / voice note 

```python
# Basic audio
client.send_audio("https://example.com/track.mp3", "39333…", sender="main")

# Voice note (WhatsApp voice bubble) — requires Ogg / OPUS
client.send_audio(
    media_id,
    "39333…",
    link=False,
    voice=True,
    sender="main",
)
```

## Document (`filename`)

```python
client.send_document(
    "https://example.com/invoice.pdf",
    recipient_id="39333…",
    caption="Your invoice",
    filename="invoice.pdf",
    sender="main",
)
```

## Sticker

```python
client.send_sticker(sticker_media_id, "39333…", link=False, sender="main")
```

## Notes

- Prefer **upload + media id** over hotlinking for production reliability.
- Hosted media URLs must be publicly reachable by Meta’s servers.
- Voice notes (`voice=True`) must be Ogg files encoded with the **OPUS** codec.
