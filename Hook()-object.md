You can use the `Hook´ class to create a Flask-based webhook to receive messages. 

### Reference

```py
whatsapp.Hook(instance, host, port, verify_token, handler)
```

- Instance: a working and initialized whatsapp.WhatsApp() instance (default: None)
- Host: the host to run the webhook on, String type (default: "localhost")
- Port: the port to run the webhook on, Int type (default: 8080)
- verify_token: the token to verify the webhook on the Facebook Dev Portal, String type (default: None)
- handler: the handler function. You can view an example [in the examples folder](https://github.com/filipporomani/whatsapp/blob/main/examples/example_hook_handler.py).
