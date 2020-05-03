Frequently Asked Questions
==========================

## Debug Mode

`HAP-NodeJS` uses the [debug](https://www.npmjs.com/package/debug) library for logging output. You can enable
all debug outputs of `HAP-NodeJS` by setting the debug environment variable like the following: `DEBUG=HAP-NodeJS:*`.  
You may want to look at the [documentation](https://www.npmjs.com/package/debug#wildcards) of debug library for greater
control over debug output.  

## How to perform a factory reset of the Accessory
To fully reset your HAP-NodeJS instance follow the following steps:
 1. Navigate into the Home App and remove the pairing of your Accessory.
 2. Stop your HAP-NodeJS application.
 3. Navigate to the directory containing your HAP-NodeJS installation and delete the `./persist` directory.
 4. Restart your HAP-NodeJS application and repair it in the Home App.
