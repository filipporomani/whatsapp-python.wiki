Use this method to send text message to a WhatsApp number.
UPDATE: Message is now and object of Message class.

```python

message = Message(instance=yourclient, content="Hello world!", to="00123456789") # this is your message instance
message.send() # this will send the message

```