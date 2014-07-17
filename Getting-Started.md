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
> Pay attention for a few seconds: Pyknx has been enhanced to fulfill the needs for Homewatcher. Make sure to install the version 2 of Pyknx or Homewatcher will not work. The --pre option is currently required to get the "pre-release" versions of Pyknx v2 and Homewatcher. Both of them are still in beta phase and without the --pre option, Pip would install the version 1 of Pyknx and tell you that no version of Homewatcher can be installed.

# First configuration
Nothing better than an example to understand how things work. Let's assume that you have an opening sensor on your entrance door. The trigger object of this sensor is linked to the Linknx object "EntranceDoorTrigger".
This object is very likely defined in your Linknx configuration with a piece of XML that looks like:

    <object flags="cwtu" gad="1/1/0" id="EntranceDoorTrigger" init="request" type="1.001">Entrance Door Opening Sensor</object>

We are going to define a configuration for Homewatcher that setups the following features:
- The alarm system will provide two modes: "Presence" to be used when the owners are at home (This mode will somehow correspond to the "off" state) and "Away" to be used whenever nobody is at home.
- A sensor named "EntranceDoor" will be watching the physical device represented by EntranceDoorTrigger.
- When in "Away" mode, opening the entrance door will fire the "Intrusion" alert immediately. As a consequence, Homewatcher will tell Linknx to put the entrance light on. For sure, any other object can be changed as well. You can imagine that Homewatcher puts a loud siren on, sends an email, etc. In this very simple example, let's stick to putting lights on.

Here is the configuration sample that translates the installation described above to reality:

``` xml
<?xml version="1.0" encoding="UTF-8"?>  
<config>  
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

> Notice how the sensor is linked to an alert and how a mode defines which sensors are to be active.


