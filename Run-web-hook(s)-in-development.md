Webhooks provide a type of "reverse" API, in that the SHF app presents a end point, to an external client or service, that can be invoked via HTTP (and usually as a POST action).  There's lot of information out there on this topic.

For a development environment, webhooks present a problem in that the end point (in our app) has to be accessible via HTTP over the internet.  To solve this problem, you can use `ngrok`.  This sets up a proxy on your machine that bridges your localhost to an external service, which in turn receives the webhook calls and forwards then to localhost.

Read about and get the tool [here](https://ngrok.com).  [This](https://www.lullabot.com/articles/exposing-callback-and-webhook-urls-on-localhost) also contains a good discussion as to how to set up `ngrok`.

Once you've installed and run the tool, you'll see something like this is your terminal window:

(image to come - in the meantime see image file in PR associated with payments)

Then, create the file `.env.development` in the app home directory, and add this line to that file:
```
SHF_DEV_WEBHOOK_HOST = '<ngrok-host-url>'
```
Where the host url is that shown in the terminal window.  For example:
```
SHF_DEV_WEBHOOK_HOST = 'http://a7c25d48.ngrok.io'
```

