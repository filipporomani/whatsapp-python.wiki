You can use the `Message` object to easily interact with messages. For example, you can reply to a message using the `reply` method.
```python
message = Message(instance=yourclient, id="MESSAGEID") # this is your message instance
message.reply("Hello world!")
```

API Reference
-------------

### Message

#### Message()

You can also create a message object using the `WhatsApp` class. This method doesn't require to pass the `instance` parameter.

```python
message = yourclient.create_message(args) # args are described below
```

Create a new message object.

##### Parameters

-   `instance` **WhatsApp object**
-   `id` **[str](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)**
-   `data` **[dict](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object)**
-   `content` **[str](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)**
-   `to` **[str](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)**
-   `rec_type` **[str](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)**

#### Message.reply(content)

Reply to a message.
Required Message() initialization parameters:
- instance
- id

#### Message.send()

Send a message.
Required Message() initialization parameters:
- instance
- to
- content

#### Message.mark_as_read()

Mark a message as read.
Required Message() initialization parameters:
- instance
- id

#### Properties

-  `Message().image` **[str](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)** - The image URL of the message.
-  `Message().video` **[str](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)** - The video URL of the message.
-  `Message().audio` **[str](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)** - The audio URL of the message.
-  `Message().document` **[str](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)** - The document URL of the message.
-  `Message().location` **[str](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)** - The location of the message.
-  `Message().interactive` **[str](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)** - The interactive reply of the message.

Each of these properties will return `None` if the message does not contain the specified content.