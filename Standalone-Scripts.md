# Table of contents
This page briefly documents the behaviour of the various standalone scripts that are part of the homewatcher package. This scripts are utilities that can be executed from the command line to benefit from Homewatcher's features.

[hwconf.py](https://github.com/2franix/homewatcher/wiki/Standalone-Scripts#hwconfpy) - Patch your Linknx configuration to make it work with Homewatcher  
[hwresolve.py](https://github.com/2franix/homewatcher/wiki/Standalone-Scripts#hwresolvepy) - Resolve your configuration to see what the actual values that will be used for your sensors are 
[hwdaemon.py](https://github.com/2franix/homewatcher/wiki/Standalone-Scripts#hwdaemonpy) - Start the Homewatcher daemon  
[hwversion.py](https://github.com/2franix/homewatcher/wiki/Standalone-Scripts#hwversionpy) - Display the current Homewatcher version

# hwdaemon.py
This script represents the Homewatcher daemon executable. It reads its configuration from the Xml file passed as argument and listens to messages from Linknx that notify object changes.

The script supports an option to daemonize the Homewatcher process so that it runs as a background service.

See `hwdaemon.py --help` to get help about its usage but if you are feeling impatient, try the following:  
`hwdaemon.py <homewatcher_config_file>`
That will run the daemon in foreground so that every message it would display will appear in your terminal.

# hwconf.py
This script is used to adapt your Linknx configuration so that the bidirectional communication between Linknx and Homewatcher will work.

To know what to do, hwconf needs:
- the original Linknx configuration
- the Homewatcher configuration

See `hwconf.py --help` to get help about its usage but in common cases, the following will work best:  
`hwconf.py -i <homewatcher_config_file> -o <modified_linknx_config> <input_linknx_config>`

Note that hwconf.py can also read and write to standard output if you need to build more complex command lines.

>If you feel this step is a pain, vote for [issue #13](https://github.com/2franix/homewatcher/issues/13)!

# hwresolve.py
This script takes an input configuration Xml for Homewatcher and writes an equivalent configuration without making use of [*class inheritance*](Configuration-Reference-Guide#sensor-classes) for sensors. Though more verbose, the output configuration is in general more human-readable, especially when tracking mistakes.

Example:
`hwresolve.py <homewatcher_config_file>`

# hwversion.py
This script output the version of the Homewatcher package.
