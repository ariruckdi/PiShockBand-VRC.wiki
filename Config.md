### Setting up the config
Open up "pishock.cfg" in the root folder of this project with a text editor of your choice. This is how the default config should look.

![grafik](https://user-images.githubusercontent.com/130049243/230344523-68ae1758-59ed-4016-af12-bd363256870f.png)

Here is what you need to set up for this to work:

Section "API":
* APITOKEN: Paste your PiShock API key here. You can get it from here: https://pishock.com/#/account
* USERNAME: Put your PiShock username here. It will be shown as the person calling the command over the API.

Section "SHARECODES":
* SHARECODES: Paste one sharecode you created on the PiShock website here. Support for multiple sharecodes will be added later.



The rest of the values you can adjust:

Section "API":
* APPNAME: The name of the app that called the PiShock API. It will be shown in the PiShock logs.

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

If VERBOSE_OUTPUT is true the script will display all config values it read on startup. You can use this to confirm your values are set correctly.


