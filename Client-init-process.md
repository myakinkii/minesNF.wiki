##Client init process

Both classic web client and tcp client support user reconnect
That means users can, for example, continue a game they started after app has been restarted

## Classic web app
Init is done magically with nowjs -> uses express' sessions?

`cookie['connect.sid']` is then used to test whether it is a new connection or not

## Tcp client
tcp client inits itself with `/iam` command with optional hash parameter of a locally stored session

It must be the first command to be sent from the client to register itself as a user or to restore session
