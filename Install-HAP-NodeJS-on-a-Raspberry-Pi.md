This is a brief guide to installing HAP-NodeJS on Raspberri Pi
Install node.js, npm, node-gyp and other things we need:
`sudo apt-get update && sudo apt-get upgrade -y && sudo apt-get dist-upgrade`

`sudo apt-get install git-core libnss-mdns libavahi-compat-libdnssd-dev -y`

`sudo apt-get install -y npm`

`wget https://nodejs.org/dist/v13.7.0/node-v13.7.0-linux-xxxxxx.tar.gz` (change xxxxxx with your architecture - check your rpi's docs or use the command "`lscpu`" to find out what the architecture is, rpi3 is armv7l)

`tar -xvf node-v13.7.0-linux-xxxxxx.tar.gz`

`cd node-v13.7.0-linux-xxxxxx.tar.gz`

`sudo cp -R * /usr/local/`

`cd ..`

`sudo npm config set registry http://registry.npmjs.org/`

`sudo npm install -g node-gyp`

`sudo npm install -g ts-node`

`sudo npm install -g typescript`

Clone the HAP-NodeJS project:

`git clone https://github.com/KhaosT/HAP-NodeJS.git`

`sudo chown -R pi ./HAP-NodeJS`

`sudo chgrp -R pi ./HAP-NodeJS`

`sudo chmod g+s ./HAP-NodeJS`

`sudo chmod u+s ./HAP-NodeJS`

Go into the directory where you cloned it:

`cd HAP-NodeJS`

Rebuild npm:

`npm rebuild`

Install modules:

`npm install`

`npm install --only=dev`

Try to run the server:

`ts-node --files src/BridgedCore.ts`

at this link there are more article about HAP-NodeJS
[http://www.fargionconsulting.com/tag/hap-nodejs/](http://www.fargionconsulting.com/tag/hap-nodejs/)