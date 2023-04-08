Webhook are useful incase you're wondering how to respond to incoming message sent by users.
An example of webhook is shown in the [hook.py](hook/hook.py) file. 


PLEASE NOTE: the webhook requires other libraries to work, you can install them using the following command;

```bash
pip install flask python-dotenv
```

This libraries are not included in the requirements.txt file because they are not required for the library to work.

## Steps to deploy the webhook to Heroku

1. Click the deploy button and the Heroku webpage will open for authentication, after authentication sit back and relax for deployment to finish. [You can deply clicking here](https://heroku.com/deploy?template=https://github.com/JAXPARROW/whatsapi-flask-webhook). NOTE: the template repo uses an outdated version of the library
1. From Heroku settings configure your Environment varibles of your WhatsAapp application.
2. Setup and verify your webhook url and token then subscribe to messages.

To learn more about webhook and how to configure in your Facebook developer dashboard please [have a look here](https://developers.facebook.com/docs/whatsapp/cloud-api/guides/set-up-webhooks).

