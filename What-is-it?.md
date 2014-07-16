# What is Homewatcher?
Put simply, Homewatcher is a Python implementation of a configurable alarm system that can interact with KNX devices.

The hardware side is handled by any KNX device that has a state represented by:
- a boolean (opening detector, smoke detector, generic binary input)
- a real value like a temperature sensor for instance
- a camera, at the cost of a little customization, though

The software side consist of a Linknx instance that interacts with the physical devices through the eibd daemon. Linknx is itself customizable but when it comes to an alarm system, its internal XML configuration is not flexible enough. That is why Homewatcher relies on Pyknx which is a Python binding for Linknx and which allows for execution of Python code whenever an object's value changes.

Please refer to Pyknx documentation to better understand how it works. In short, a Pyknxcommunicator daemon receives notifications from Linknx when objects change. This daemon embeds a set of customized Python modules that handle Linknx events. Those modules represent the core of Homewatcher.
