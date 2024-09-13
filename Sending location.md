To send a location you can use the ```send_location``` method. You can specify the latitude, longitude, name, address and the recipient id.

```python
>>> messenger.send_location(
        lat=1.29,
        long=103.85,
        name="Singapore",
        address="Singapore",
        recipient_id="255757xxxxxx",
        sender=0,
    )
```
