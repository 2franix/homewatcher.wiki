# In a nutshell
This page documents the steps required to configure a machine from scratch. All these steps are:
- install eibd and linknx
- optionally, install pip, a package manager for python
- install the pyknx and homewatcher python packages
- put together a configuration file for homewatcher
- automatically patch your linknx config to make it interact with homewatcher
- play!

# Linknx
First things first: you have to install eibd and Linknx if not yet done. The configuration of those pieces of software is beyond the scope of this article. I assume that you already know what Linknx is, how it is configured and how it interacts with your physical KNX devices.

# Python
You also have to install a Python environment, **version 3** or any later version. **Neither Homewatcher nor Pyknx will work with Python 2.** If you plan to install Pyknx and Homewatcher on a GNU/Linux machine, it is very likely that your distribution packages Python 3. Refer to the package manager suitable to your distribution to know how to install them.
On Debian, the following should work:
```aptitude install python3```

# Pip (optional)
Pip is a package manager for Python. It is the easiest way to install Pyknx and Homewatcher though you can install those two packages by other means.
On Linux boxes, Pip is often packaged with Python 3 or as a separate package. On Debian, run:
```aptitude install python3-pip```

# Pyknx and Homewatcher packages
Both [Pyknx](https://pypi.python.org/pypi/pyknx/) and [Homewatcher](https://pypi.python.org/pypi/homewatcher) are presented as self-installing Python packages (i.e a set of modules in a dedicated namespace) that are intended to be deployed within your Python environment. These packages are available on the Python Package Index (PyPI).

You can install them with Pip or by hand, depending on the option you like best.

## With Pip
No need to go to PyPI if you installed Pip in the previous step. Depending on how you installed Pip, the executable may be ```pip``` or ```pip3```. The latter applies if you installed the Debian python3-pip package.  
On a Debian box, you can install Pyknx and Homewatcher (in this order) with  
`pip3 install pyknx`  
`pip3 install homewatcher`  
> Pay attention : Pyknx has been enhanced in version 2 to fulfill the needs for Homewatcher. Make sure to **install the version 2 of Pyknx** or Homewatcher will not install.

## Without Pip
Though a bit more manual, this process is simple to achieve if you have trouble installing Pip:
- Download the *.tar.gz archive on the PyPI page that corresponds to [Pyknx](https://pypi.python.org/pypi/pyknx/) and [Homewatcher](https://pypi.python.org/pypi/homewatcher)
- Uncompress the archive with, for instance, ```tar -xzf <archivename>.tar.gz```  
- Enter the uncompressed folder and execute ```./setup.py install``` as root. If you do not have root privileges or if you do not want to deploy those packages for all users, you can still deploy Python packages in your user space by appending the ```--user``` option to the command line. Refer to distutils documentation or run ```./setup.py --help``` for the complete set of options that can be passed to setup.py.
> Again, if Homewatcher fails to install, make sure you installed Pyknx version 2 or above.

# First configuration
## Linknx
Nothing better than an example to understand how things work. Let's assume that you have the following Linknx configuration:

``` xml
{{Getting-Started.linknx.conf.xml}}
```

Save this configuration to the file linknx.conf.xml for future reference in this tutorial.
Do not worry about the "Mode" and "EntranceDoorEnabled" objects for now. You will understand their purpose in a few minutes. 
Notice the use of a non-default port for Linknx's xml server so that you can try this config out without interfering with any already running instance.

## Homewatcher
We are going to define a configuration for Homewatcher that setups the following features:
- The alarm system will provide two modes: "Presence" to be used when the owners are at home (This mode will somehow correspond to the "off" state of the alarm) and "Away" to be used whenever nobody is at home.
- A sensor named "EntranceDoor" will be watching the physical device represented by EntranceDoorTrigger.
- When in "Away" mode, opening the entrance door will fire the "Intrusion" alert immediately. As a consequence, Homewatcher will tell Linknx to put the entrance light on. For sure, any other object can be changed as well. You can imagine that Homewatcher puts a loud siren on, sends an email, etc.

Here is the configuration sample that translates the description above to reality:

``` xml
{{Getting-Started.homewatcher.conf.xml}}
```

Save this configuration to the file homewatcher.conf.xml for future reference in this tutorial. 
Again, notice the use of a non-default port for the daemon so that you can run this test next to a production instance of Homewatcher.

Notice how the sensor is linked with an alert and how a mode defines which sensors are to be active.  
The "Mode" object that we defined in Linknx is used to store the currently active mode. This allows other applications (e.g a visualization software like Knxweb) to get the information. Similarly, the enabled/disabled status of each sensor is stored in a dedicated Linknx object. Again, that allows visualization softwares to get and display the information. 

For a more comprehensive documentation about the meaning of this configuration sample and all other cool features of Homewatcher, please refer to the [Configuration Reference Guide](Configuration-Reference-Guide) page.

## Adapt Linknx configuration.
In order to have Homewatcher receive events from Linknx whenever the objects that are of interest for the alarm system change, the original configuration for Linknx has to be slightly patched. This step is smoothly handled by the hwconf.py utility:

```
hwconf.py -i homewatcher.conf.xml -o linknx.conf.patched.xml linknx.conf.xml
```

This command reads the original configuration for both Linknx and Homewatcher and outputs to the file linknx.conf.patched.xml the configuration to load in Linknx to be able to run Homewatcher.
> Note that it could be possible to adapt Homewatcher in order to get rid of this step. See [issue #13](https://github.com/2franix/homewatcher/issues/13).

## Let's start!
Everything is ready. You can now start Linknx with the configuration file *linknx.conf.patched.xml*
```
linknx -clinknx.conf.patched.xml
```  

 then start the Homewatcher daemon
```
hwdaemon.py homewatcher.conf.xml
```

That's all! Now, experiment the modes *Presence* and *Away* by changing the value of the *Mode* object. There are numerous ways to change the value of an object but since you have Pyknx, the simplest one is to run:
```
# Set the alarm mode to 'Presence'
pyknxwrite.py -p 1030 Mode 1

# Set the alarm mode to 'Away'
pyknxwrite.py -p 1030 Mode 2
```
For instance, make sure the door is closed and switch to the 'Away' mode. Simulate the opening of the entrance door:
```
pyknxwrite.py -p 1030 EntranceDoorTrigger on
```
 
and check that the entrance light is now on:
```
pyknxread.py -p 1030 EntranceLight
```

I agree this is not very dissuasive to repulse intruders but this is the proof that everything works!  
This sample configuration demonstrates only a little subset of Homewacher's capabilities. Refer to the [full reference guide for configuration](https://github.com/2franix/homewatcher/wiki/Configuration-Reference-Guide) to make the most of it.   
Amongst features that are worth understanding:
- specifying a delay before a sensor becomes actually activated after a mode has been activated. For instance, it may be useful to wait for a few seconds before watching after the garage door in order to be able to open it and drive the car out of it
- preventing a sensor from being activated if a criterion is not matched. For instance, do not start activation timer for the garage door until the entrance door is closed.
- using persistence objects to track alerts that have been fired or sensors that have been triggered. Even once the alert has ended, those persistence objects can help you diagnose which alerts have been raised at a glance. Those objects can also be used to manually stop the alert when it is running.
- using inhibition objects to temporarily block an alert from being fired, even if some sensors get triggered. This is useful to allow someone to get into your home for a short while without having to switch to another mode.
- avoiding copying/pasting configuration that is common amongst several sensors by defining [sensor classes](Configuration-Reference-Guide#sensor-classes). Though it is definitely an advanced -thus optional- feature, it can be very elegant to address complex configurations with a very little amount of xml.
