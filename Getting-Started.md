# Linknx
First things first: you have to install eibd and Linknx if not yet done. The configuration of those pieces of software is out of the scope of this article. I assume that you already know what Linknx is, how it is configured and how it interacts with your physical KNX devices.

# Python
You also have to install a Python environment, **version 3** or any later version. **Neither Homewatcher nor Pyknx will work with Python 2.** If you plan to install Pyknx and Homewatcher on a GNU/Linux machine, it is very likely that your distribution packages Python 3. Refer to the package manager suitable to your distribution to know how to install them.

# Pip
Pip is a package manager for Python. It is the easiest way to install Pyknx and Homewatcher though you can install those two packages by other means. Again, on Linux boxes, it is very likely that either Pip is packaged with Python 3 or as a separate package. I recommend installing those packages if you have no preference.

# Pyknx and Homewatcher packages
Both Pyknx and Homewatcher are presented as Python packages (i.e a set of modules in a dedicated namespace) that are intended to be deployed within you Python environment. These packages are available on the Python Package Index (PyPI). If you installed Pip in the previous step, you can install Pyknx and Homewatcher with  
`pip install --pre pyknx`  
`pip install --pre homewatcher`  
> Pay attention : Pyknx has been enhanced in version 2 to fulfill the needs for Homewatcher. Make sure to install the version 2 of Pyknx or Homewatcher will not work. The --pre option is currently required to get the "pre-release" versions of Pyknx v2 and Homewatcher. Both of them are still in beta phase and without the --pre option, Pip would install the version 1 of Pyknx and tell you that no version of Homewatcher can be installed.

# First configuration
## Linknx
Nothing better than an example to understand how things work. Let's assume that you have the following Linknx configuration:

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<config>
	<services>
		<xmlserver port="1030" type="inet"/>
	</services>
	<objects>
		<object flags="cwtu" gad="0/0/1" id="EntranceLight" init="request" type="1.001">Entrance light bulb</object>
		<object flags="cwtu" gad="0/0/2" id="EntranceDoorTrigger" init="request" type="1.001">Entrance door opening sensor</object>

		<!-- Objects defined for Homewatcher, see below for details -->
		<object flags="u" gad="0/0/3" id="Mode" init="1" type="5.xxx">Integer value that represents the alarm mode currently active</object>
		<object flags="rt" gad="0/0/4" id="EntranceDoorEnabled" init="off" type="1.001">Value indicating whether the entrance door surveillance is currently on or off</object>
	</objects>
</config>
```
Save this configuration to the file linknx.conf.xml for future reference in this tutorial.
Do not worry about the "Mode" and "EntranceDoorEnabled" objects for now. You will understand their purpose in a few minutes. 
Notice the use of a non-default port for Linknx's xml server so that you can try this config out without interfering with any already running instance.

## Homewatcher
We are going to define a configuration for Homewatcher that setups the following features:
- The alarm system will provide two modes: "Presence" to be used when the owners are at home (This mode will somehow correspond to the "off" state of the alarm) and "Away" to be used whenever nobody is at home.
- A sensor named "EntranceDoor" will be watching the physical device represented by EntranceDoorTrigger.
- When in "Away" mode, opening the entrance door will fire the "Intrusion" alert immediately. As a consequence, Homewatcher will tell Linknx to put the entrance light on. For sure, any other object can be changed as well. You can imagine that Homewatcher puts a loud siren on, sends an email, etc. In this very simple example, let's stick to putting lights on.

Here is the configuration sample that translates the description above to reality:

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<config>
	<services>
		<daemon port="1031"/> 
	</services>
	<modes objectId="Mode">  
		<mode name="Presence" value="1"/>  
		<mode name="Away" value="2">  
			<sensor>EntranceDoor</sensor>  
		</mode>  
	</modes>  
	<alerts>  
		<alert name="Intrusion">  
			<event type="sensor joined">  
				<action type="set-value" id="EntranceLight" value="on"/>  
			</event>   
		</alert>  
	</alerts>   
	<sensors>  
		<sensor type="boolean" name="EntranceDoor" alert="Intrusion" watchedObjectId="EntranceDoorTrigger" enabledObjectId="EntranceDoorEnabled"/>  
	</sensors>  
</config>  
```

Save this configuration to the file homewatcher.conf.xml for future reference in this tutorial. 
Again, notice the use of a non-default port for the daemon so that you can run this test next to a production instance of Homewatcher.

Notice how the sensor is linked with an alert and how a mode defines which sensors are to be active.  
The "Mode" object that we defined in Linknx is used to store the currently active mode. This allows for other application (e.g Knxweb) to get the information. Similarly, the enabled/disabled status of each sensor is stored in a dedicated Linknx object. Again, that allows a supervisor to get and display the information. 

For a more comprehensive documentation about the meaning of this configuration sample, please refer to the [Configuration Reference Guide](Configuration-Reference-Guide) page.

## Adapt Linknx configuration.
In order to have Homewatcher receive events from Linknx whenever the objects that are of interest for the alarm system change, the original configuration for Linknx has to be slightly patched. This step is smoothly handled by the hwconf.py utility:

```
hwconf.py -i Homewatcher.conf.xml -o linknx.conf.patched.xml linknx.conf.xml
```

This command reads the original configuration for both Linknx and Homewatcher and outputs to the file linknx.conf.patched.xml the configuration to load in Linknx to be able to run Homewatcher.

## Let's start!
Everything is ready. You can now start Linknx with the configuration file linknx.conf.patched.xml then start the Homewatcher daemon with the following command:

```
hwdaemon.py homewatcher.conf.xml
```

You can append a trailing '&' to this command if you want to detach the process and make it run as a background service. I suggest you do not do that for now as Homewatcher will output messages to the console which may be of help in case something goes wrong.

That's all! Now, experiment the modes "Presence" and "Away" by switching the "Mode" object. There are numerous ways to change the value of an object but since you have Pyknx, the simplest one is to run:
```
# Set the alarm mode to 'Presence'
pyknxwrite.py Mode 1

# Set the alarm mode to 'Away'
pyknxwrite.py Mode 2
```
For instance, make sure the door is closed and switch to the 'Away' mode. Open the entrance door and check that the entrance light is now on. I agree this is not very dissuasive to repulse intruders but this is the proof that everything works!  
This sample configuration demonstrates only a little subset of Homewacher's capabilities. Refer to the [full reference guide for configuration](https://github.com/2franix/homewatcher/wiki/Configuration-Reference-Guide) to make the most of it.   
Amongst features that are worth understanding:
- specifying a delay before a sensor becomes actually activated after a mode has been activated. For instance, it may be useful to wait for a few seconds before watching the garage door in order to be able to open it and drive the car out of it
- preventing a sensor from being activated if a criterion is not matched. For instance, do not start activation timer for the garage door until the entrance door is closed.
- using persistence objects to track alerts that have been fired or sensors that have been triggered. Even once the alert has ended, those persistence objects can help you diagnose which alerts have been raised at a glance. Those objects can also be used to manually stop the alert when it is running.
- using inhibition objects to temporarily block an alert from being fired, even if some sensors get triggered. This is useful to allow someone to get into your home for a short while without having to switch to another mode. And some alerts like fire alerts, it does not make much sense to have a mode that does not activate its sensors. In that case, inhibition is the only way to prevent smoke detectors to trigger your siren in case of false positives.
- avoiding copying/pasting configuration that is common amongst several sensors by defining [sensor classes](Configuration-Reference-Guide#sensor-classes). This is advanced feature that can be very elegant to address complex configurations with a very little amount of xml.
