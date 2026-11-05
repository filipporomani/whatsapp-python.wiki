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

## Audio / voice note (4.4.0)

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

## Document (4.4.0 `filename`)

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
