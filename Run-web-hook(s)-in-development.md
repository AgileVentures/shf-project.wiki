Webhooks provide a type of "reverse" API, in that the SHF app presents a end point, to an external client or service, that can be invoked via HTTP (and usually as a POST action).  There's lot of information out there on this topic.

For a development environment, webhooks present a problem in that the end point (in our app) has to be accessible via HTTP over the internet.  To solve this problem, you can use `ngrok`.  This sets up a proxy on your machine that bridges your localhost to an external service, which in turn receives the webhook calls and forwards then to localhost.

Read about and get the tool [here](https://ngrok.com).  [This](https://www.lullabot.com/articles/exposing-callback-and-webhook-urls-on-localhost) also contains a good discussion as to how to set up `ngrok`.

### Running ngrok with SHF:

#### 1. Run `ngrok` from the command line (terminal):

 `ngrok http <port-your-rails-app-uses>`

  - If you're running on the **default Rails port 3000** you'll see something like

     _Rails 5.1.0 application starting in development on http://0.0.0.0:3000_

     when you start the application.  The **port number** is the number that comes at the end of that line, after the `:`

     And you can start ngrok like this:
```
      ngrok http 3000
```


#### 2. Once `ngrok` starts, you'll see something like this is your terminal window:

![Terminal Output showing ngrok running](https://raw.githubusercontent.com/AgileVentures/shf-project/develop/docs/wiki/ngrok_terminal_output.png)

#### 3. Add ENV variables to `.env.development`

Create the file `.env.development` in the app home directory (if it doesn't already exist), and add this line to that file:
```
SHF_DEV_WEBHOOK_HOST = '<ngrok-host-url>'
```
Where the host url is that shown in the terminal window.  For example:
```
SHF_DEV_WEBHOOK_HOST = 'http://a7c25d48.ngrok.io'
```

#### 4. You may need to whitelist ngrok 

You may need to 'whitelist' the ngrok IP address so that your rails server will allow the connection from that remote (IP) address.  To do so, add the following line to your `config/environments/development.rb` file:

```
config.web_console.whitelisted_ips = '207.159.142.100'
```

Replace '207.159.142.100' with the IP address that ngrok uses to connect to your local machine.  

You can see the address in your rails logs, or go to the webpage that displays your ngrok status (whatever the terminal windows shows for the "Web Interface" [usually `http://localhost:4040`]) and look for the IP address.
If you don't see an IP address (a group of numbers), then you can take URL given for the ngrok server (probably something like "tunnel.us.ngrok.com") and look up the IP address.  You can Google for websites that will tell you the IP address of a website or URL, or you can `ping` the url at the commandline and see the IP address shown.




