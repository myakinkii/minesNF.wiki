## Setup (tested with node v6x, no mongo required to run)
* clone repo
* go to dir
* npm install

## Run
  `node ServMain`
  server listens 8080 for http and 8081 for tcp connections.

## Debug
Any additional argument is just used as DEBUG switch to enable output of requests and response events to console
  `node ServMain dbg`
  [[/images/dbg.png|Like this]]