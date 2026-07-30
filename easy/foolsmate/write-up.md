# [Fools Mate](https://tryhackme.com/room/foolsmate)

Find open ports:

```
nmap $IP -p- -T5 --verbose
```

```
PORT   STATE SERVICE
22/tcp open  ssh
80/tcp open  http
```

Two ports are open: port 22 and port 80.

Find out what is running on each port:

```
nmap $IP -p- 22,80 -sV
```

```
22/tcp open  ssh     OpenSSH 9.6p1 Ubuntu 3ubuntu13.16 (Ubuntu Linux; protocol 2.0)
80/tcp open  http    Node.js Express framework
```

Next, I try to `ssh` into machine:

```
ssh $IP -p 22
```

```
Permission denied (publickey).
```

That doesn't work.

Next, Browse to see what is being served on port 80. I can see a chess board. I try to play the mate in one, but it is blocked. Any other move that is not winning seems to be allowed.

I try to enumerate further with `gobuster`, but find nothing interesting.

I do find some javascript at `/js/app.js`, but there is no flag, and no clear way to exploit it.

I expect that the checkmate is only being blocked on the client side. I open up [Zap by Checkmarx](https://www.zaproxy.org/) to enable breakpoints so I can inspect and modify the requests.

To move the rook, the request body contains JSON like this:

```
{"from":"a1","to":"a2"}
```

So, I modify the `"to"` square to be `"a8"`, which would be mate in one:

```
{"from":"a1","to":"a8"}
```
I 'step' through to send the request. The web app promptly reveals the flag.
