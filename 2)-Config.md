### Setting up the config
After running the program for the first time you should see this setup window:
![grafik](https://user-images.githubusercontent.com/130049243/233597216-3fbbfe10-2b6a-42f0-8a67-6e10e954467d.png)

Here is what you need to set up for this to work:
* API Key: Paste your PiShock API key here. You can get it from here: https://pishock.com/#/account
* Username: Put your PiShock username here. It will be shown as the person calling the command over the API.
* Sharecode: Paste one sharecode you created on the PiShock website here. Support for multiple sharecodes will be added later.
* IP/Port: The IP and port the program will get the OSC messages from. Defaults to localhost, dont change if you are running VRChat on the same PC.

The safety settings below can be set up to you personal preferences. Afterwards just hit "Save config" and the program should start. The section below can be ignored if you are just trying to set up the program.

### The created config
The config file is located at %appdata%/PiShock-OSC. Following is an explanation of all values, normally you shouldn't have to edit the config by hand.

Section "API":
* APITOKEN: Paste your PiShock API key here. You can get it from here: https://pishock.com/#/account
* USERNAME: Put your PiShock username here. It will be shown as the person calling the command over the API.
* APPNAME: The name of the app that called the PiShock API. It will be shown in the PiShock logs.

Section "SHARECODES":
* SHARECODES: Paste one sharecode you created on the PiShock website here. Support for multiple sharecodes will be added later.

Section "SAFETY":
* MAX_INTENSITY: The maximum intensity in percent. The script will never send commands above this intensity to the PiShock API. (Integer between 1 and 100)
* MAX_DURATION: The maximum duration in seconds. The script will never send commands above this duration to the PiShock API. (Integer between 1 and 15)
* SLEEPTIME_OFFSET: The minimum time between PiShock events (i.e. shocks, vibrations or beeps) the script will wait. (Float between 0 and 100)
* ONLY_LIMIT_SHOCKS: If set to True the script will apply the maximums for duration or intensity to shocks only. (Bool, set to True or False)
* DISABLE_SHOCKS: If set to True the script will never send shock events. (Bool, set to True or False)

Section "SETTINGS":
* IP: The IP to get OSC messages from. Set to localhost by default. Set this to your Quests IP when playing standalone.
* PORT: The Port VRChat is sending OSC messages to. Usually the default should be fine unless you configured it differently.

Section "DEBUG":
* VERBOSE_OUTPUT: If set to true the script will send VERY detailed outputs to the console. Use for setup, then set to Talse. (Bool, set to True or False)



