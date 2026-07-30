# [Fools Mate, Revenge](https://tryhackme.com/room/foolsm8v2)

I browse to port 3000 and am presented with chess board with a mate in one (same as in the first 'Fools Mate' room). In the last room, the restriction preventing you from making the checkmate was only client-side. I used Zap to inspect the requests.

So, I again open up Zap to investigate the request and response bodies.

I move the rook to make the checkmate and the response contains this:

```
{"ok":true,"move":"a6a8","fen":"R5k1/5ppp/8/8/8/8/5PPP/6K1 b - - 5 3","status":"checkmate","turn":"b","winner":"white","locked":true,"message":"Checkmate! No reward for you.","reason":"reward gate closed: session.config.unlocked is not set"}
```

The browser does not render any 'reason' for the checkmate, but the response body does contain that hint.

So, I need to find a way to set `session.config.unlocked` to `true`, maybe.

I tried to simply add it as a key in the request JSON:

```
{"from":"a1","to":"a8", "session.config.unlocked": true}
```

Unsurprisingly, this did not work.

There was nothing of note in my browser cookies or local storage. Maybe there's an API endpoint that can be used to set this value on the server side. Once I figured this could be prototype pollution, I went to [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) to try some payloads.

I started by setting the JSON body to this:

```
{
    "__proto__": {
        "unlocked": true
    }
}
```

However, this did not work. Next, I tried polluting the prototype using the `constructor` property instead:

```
{
    "constructor": {
        "prototype": {
            "unlocked": true,
        }
    }
}
```

This did indeed reveal the flag.
