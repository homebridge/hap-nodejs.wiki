Note: This is outdated and will not work anymore. A new guide will be available soon.  

To add more than the default Test Accessories to HAP-NodeJS is quite simple. In Core.js before the `generateLightService()` function, you can add the following:  


    //First create and set up an accessory controller for this accessory.
    var accessoryController_accessoryName = new AccessoryController_Factor.AccessoryController();
    var infoService_accessoryName = generateInfoService("Test", "Rev 1", "A1S2NASF88EW", "Oltica");
    var lightService_accessoryName = generateLightService()
    accessoryController_accessoryName.addService(infoService_accessoryName);
    accessoryController_accessoryName.addService(lightService_accessoryName);

    //Now that we have created the accessory controller, create and set up the accessory
    var accessoryName = new accessory_Factor.Accessory("Test", "1A:2B:3C:4D:5E:FF", storage,parseInt(11822), "031-45-154", accessoryController_accessoryName);
    accessoryName.publishAccessory();


The parameters for `generateInfoService()` are:  
1. Accessory name  
2. Accessory model  
3. Serial number (this does not have to be unique)  
4. Manufacturer

You can put whatever you want to see in the app for those values.

The parameters for generating the accessory are:  
1. Accessory name  
2. Identifier (in the format of a MAC address, should be unique)  
3. The storage variable created at the beginning of Core.js  
4. The port you want the server to listen on for this accessory. Note that you need two ports, the port you specify here and the one above it. In this example, it would use ports 11822 and 11823, so the next available port would be 11824.  
5. The PIN you will use to pair the device to your phone with.  
6. The accessory controller you created above.  

For more information, see the issue on this topic:  
https://github.com/KhaosT/HAP-NodeJS/issues/1