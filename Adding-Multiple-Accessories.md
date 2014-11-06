Adding accessories to your installation of HAP-NodeJS is simple. This guide gives an overview of the steps you need to do to add your own accessories.

1. Stop any currently running instances of the HAP-NodeJS server.
1. Make sure you are running the latest version of the code. Do this by checking out the repository again or running `git update`.
1. Duplicate one of the accessory scripts in the accessories folder.
1. Once you have duplicated it, customizing your accessory is as simple as changing the values provided in the file. Make sure that you make the `username` property unique between all the accessories you add and the ones that came with the installation. It is not recommended to change the `pincode` property without fully understanding the restrictions on HomeKit PINs (they cannot be too easy to guess, etc).
1. After you have finished editing the file, save and close it. Run the server again (`node Core.js`) and you should be all finished adding your custom accessory. 