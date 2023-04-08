Use this method to mark a previously sent text message as read.

```python
msg = Message(instance=yourclient, id="MESSAGEID")
msg.mark_as_read()
```