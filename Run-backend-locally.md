## Setup
**tested with node v6x, no mongo required to run**

**was unable to run with newer version of node (8 or later)**
* clone repo
* cd to minesNF
* npm install

### Clean ubuntu 14.04.5 LTS setup (digital ocean droplet)
```
#!/bin/bash
sudo apt-get update
sudo apt-get install build-essential

curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
sudo apt-get install -y nodejs

apt-get install git
git clone https://github.com/myakinkii/minesNF.git

cd minesNF/
npm install
```

This installs even node v4.9.1 as for some reasons instead of version 6 I got 8

As I do not care much about security of this stuff all this can be done as local root.

After this we even can put upstart script to `/etc/init` to run the shit
```
description "minesnf.com nodeJs server"
author      "Alex Myakinky myakinkii@gmail.com"

# used to be: start on startup
# until we found some mounts weren't ready yet while booting:
start on started mountall
stop on shutdown

# Automatically Respawn:
respawn
respawn limit 99 5

script
    exec /usr/bin/node /root/minesNF/ServMain.js >> /var/log/node.log 2>&1
end script
```

### Add new UI to server
 

## Run
`node ServMain`

server listens 8080 for http and 8081 for tcp connections.

## Debug
Any additional argument is just used as DEBUG switch to enable output of requests and response events to console

`node ServMain dbg`

[[/images/dbg.png|Like this]]