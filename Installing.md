This is a brief guide to installing HAP-NodeJS on an Ubuntu/Debian system.

1. Install node.js, npm, node-gyp and other things we need:  
     ``sudo apt-get update``  
     ``sudo apt-get install git-core libnss-mdns libavahi-compat-libdnssd-dev``.  
     ``wget https://nodejs.org/dist/latest-v7.x/node-v7.10.0-linux-xxxxxx.tar.gz``  (change xxxxxx with your architecture - check your rpi's docs or use the command "lscpu" to find out what the architecture is, rpi3 is armv7l)  
     ``tar -xvf node-v7.10.0-linux-xxxxxx.tar.gz``  
     ``cd node-v7.10.0-linux-xxxxxx.tar.gz``  
     ``sudo cp -R * /usr/local/``  
     ``cd ..``  
     ``sudo npm config set registry http://registry.npmjs.org/``  
     ``sudo npm install -g node-gyp``  

1. Clone the HAP-NodeJS project:  
     ``git clone https://github.com/KhaosT/HAP-NodeJS.git``  

1. Go into the directory where you cloned it:  
    ``cd HAP-NodeJS``  

1. Rebuild npm:  
    ``npm rebuild``  

1. Install modules:  
    ``npm install``

1. Try to run the server:  
    ``node Core.js``  

There is a really small chance that some modules will be missing. If errors occur, install these using ``npm install <module name>``, replacing ``<module name>`` with the name of the module it is missing. After installing the module it wanted, run ``npm rebuild`` and try to run the server again with ``node Core.js``. Repeat installing missing modules until the server launches with no errors. HAP-NodeJS is now all set up.

YouTube Tutorial for installation on Raspberry Pi: https://youtu.be/3RmuXn8eS9s