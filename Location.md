# Location

## Send a location pin

```python
client.send_location(
    lat="37.7749",
    long="-122.4194",
    name="San Francisco",
    address="California, USA",
    recipient_id="39333…",
    sender="main",
)
```

`name` and `address` are optional (default `None`); when omitted they are left out of the request:

```python
client.send_location(lat="37.7749", long="-122.4194", recipient_id="39333…", sender="main")
```

`send_location` and `send_location_request` also accept keyword-only `recipient=` (BSUID) and `recipient_type=`, see [Sending text](Sending-text).

## Request the user’s location (4.4.0)

Shows a **Send location** button. When the user shares, you receive a normal `location` inbound message on your webhook.

```python
client.send_location_request(
    body="Please share your location so we can help.",
    recipient_id="39333…",
    sender="main",
)
```

## Reading inbound locations

```python
@client.on_message
async def on_message(message):
    if message.type == "location":
        loc = message.location
        print(loc["latitude"], loc["longitude"])
```
