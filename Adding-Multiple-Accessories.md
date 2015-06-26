Adding accessories to your installation of HAP-NodeJS is simple. This guide gives an overview of the steps you need to do to add your own accessories.

1. Stop any currently running instances of the HAP-NodeJS server.
1. Make sure you are running the latest version of the code. Do this by checking out the repository again or running `git update`.
1. Duplicate one of the accessory scripts in the accessories folder.
1. Once you have duplicated it, customizing your accessory is as simple as changing the values provided in the file. Make sure that you make the `username` property unique between all the accessories you add and the ones that came with the installation. It is not recommended to change the `pincode` property without fully understanding the restrictions on HomeKit PINs (they cannot be too easy to guess, etc).
1. After you have finished editing the file, save and close it. Run the server again (`node Core.js`) and you should be all finished adding your custom accessory. 

There is a second way to add multiple accessories at once, which requires **more programming skills** though. Accessories can be nested in accessory factories, which do not return ONE accessory to the server but an ARRAY of accessories. So if you have 10s of similar accessories, for example all your room thermostats or all your home lights, this might be the way to go. There is a sample in the accessories directory: **KNX_Dimmers_accfactory.js.sample.js**