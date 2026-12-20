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

Other helpers: `get_media(media_id)`, `query_media_url(media_id)`, `download_media(url, mime_type, file_path="temp")`, `delete_media(media_id)`.

`get_media(media_id, phone_number_id=None)` returns the full lookup response: `id`, `url`, `mime_type`, `sha256`, `file_size` (and `messaging_product`). The `url` expires after 5 minutes. `query_media_url` returns just the `url`. `query_media_url` and `delete_media` take an optional keyword-only `phone_number_id=`: the request is only processed when it matches the business number that owns the media.

Upload MIME types are detected correctly for e.g. `.3gp` (`video/3gpp`) and `.amr` (`audio/amr`).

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
- The extension is picked from the MIME type (and a more specific response `Content-Type` wins), e.g. `txt`, `mp3`, `doc`, `docx`. `AsyncWhatsApp.download_media` handles disk errors like the sync one.
- Downloading a received file was not verified live against the Cloud API.
- `upload_media` raises `FileNotFoundError` if the path is not a file. Errors from Meta raise typed exceptions ([Errors](Errors)).
- On `AsyncWhatsApp`, `await` each of these calls.

## Captions

For `send_image`, `send_video`, `send_document` the caption is optional: `None` or an empty string is omitted from the request, and a caption longer than 1024 characters raises `ValueError` before any request.

## Users with a username

All media senders also accept keyword-only `recipient=` (BSUID) and `recipient_type=`, see [Sending text](Sending-text).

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
