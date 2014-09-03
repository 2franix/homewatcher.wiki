<!-- Generate the final documentation file with homewatcher.generatedoc.py -->
Configuration Reference Guide

This page is a comprehensive documentation of the Xml configuration of Homewatcher.

The most usual way to proceed is to save the Xml data to a file whose filename is given as an argument of the Homewatcher daemon. Please refer to the [Getting Started page](https://github.com/2franix/homewatcher/wiki/Getting-Started) for details. Advanced user may prefer start a daemon from a Python script. In that case, creating an instance of `homewatcher.configuration.Configuration` programmatically may be suitable as well.

Let's consider and detail the following configuration sample that covers the most commonly used features of Homewatcher:
```xml
<?xml version="1.0" ?>
<config>
	<services>
		<linknx host="localhost" port="1030"/>
		<daemon host="localhost" port="1031"/>
	</services>
	<modes objectId="Mode">
		<mode name="Presence" value="1">
			<sensor>GarageTemperatureProbe</sensor>
			<event type="entered">
				<action type="send-email" to="notify@bar.com"/>
				<action type="copy-value" from="Mode" to="AppliedMode"/>
			</event>
			<event type="left">
				<action type="set-value" id="" value=""/>
			</event>
		</mode>
		<mode name="Away" value="2">
			<sensor>EntranceDoor</sensor>
			<sensor>GarageDoor</sensor>
			<sensor>GarageTemperatureProbe</sensor>
			<event type="entered">
				<action type="send-email" to="notify@bar.com"/>
				<action type="copy-value" from="Mode" to="AppliedMode"/>
			</event>
		</mode>
		<mode name="Night" value="3">
			<sensor>EntranceDoorOpening</sensor>
			<sensor>GarageTemperatureProbe</sensor>
			<event type="entered">
				<action type="send-email" to="notify@bar.com"/>
				<action type="copy-value" from="Mode" to="AppliedMode"/>
			</event>
			<event type="left">
				<action type="copy-value" from="AppliedMode" to="PreviousMode"/>
			</event>
		</mode>
	</modes>
	<alerts>
		<alert name="Intrusion" persistenceObjectId="IntrusionPersistence" inhibitionObjectId="IntrusionInhibition">
			<event type="activated">
				<action type="send-email" to="intrusion@foo.com">Intrusion alert!</action>
				<action type="set-value" id="Siren" value="on"/>
			</event>
			<event type="paused">
				<action type="set-value" id="Siren" value="off"/>
			</event>
		</alert>
		<alert name="Temperature" persistenceObjectId="TemperaturePersistence">
			<event type="activated">
				<action type="set-value" id="GarageFan" value="on"/>
			</event>
			<event type="paused">
				<action type="set-value" id="GarageFan" value="off"/>
			</event>
		</alert>
	</alerts>
	<sensors>
		<sensor name="EntranceDoor" type="boolean" watchedObjectId="EntranceDoorTrigger" enabledObjectId="EntranceDoorEnabled" alert="Intrusion" activationDelay="60" prealertTimeout="30" postalertTimeout="300"/>
		<sensor name="GarageDoor" type="boolean" watchedObjectId="GarageDoorTrigger" enabledObjectId="GarageDoorEnabled" alert="Intrusion" activationDelay="10" prealertTimeout="0" postalertTimeout="300">
			<activationCriterion type="and">
				<activationCriterion type="sensor" sensor="EntranceDoor" whenTriggered="false"/>
				<activationCriterion type="sensor" sensor="GarageDoor" whenTriggered="false"/>
			</activationCriterion>
		</sensor>
		<sensor name="GarageTemperatureProbe" alert="Temperature" type="float" activationDelay="0" prealertTimeout="0" postalertTimeout="0" upperBound="45" hysteresis="2"/>
	</sensors>
</config>

```

# `<services/>` Services Section

## `<linknx/>` Connection with Linknx
Declares the connection with the Linknx daemon:
- host: name or IP address of the server machine running the Linknx daemon 
- port: TCP port the XML server of Linknx is listening on (see xmlserver directive in Linknx configuration)
This element is optional and defaults to `<linknx host="localhost" port="1028"/>`.

## `<daemon/>` Setup of the underlying Pyknx communicator
Homewatcher is built on top of a [Pyknx communicator ](https://github.com/2franix/pyknx) to interact bidirectionally with Linknx. 
- host: name or IP address of the interface the Pyknx communicator will bind to. This is very likely to be "localhost".
- port: port the Pyknx communicator will bind to for incoming requests from Linknx.
This element is optional and defaults to `<daemon host="localhost" port="1029"/>`.

# `<modes/>` Alarm Modes Declaration
The alarm system can run in various modes, to reflect the different uses of your installation. For instance, you may want to define a mode to use when not at home so that your windows and doors can be monitored and another mode when you are at home.
This element must have a single attribute "objectId" that declares the name of the Linknx object that will store the integer value associated with the active mode.


## `<mode/>` Definition of a Mode 
This element must declare at least two attibutes:
- name: a string of characters that uniquely identifies the mode.
- value: an integer value that corresponds that will be stored in the object referred to by `<modes objectId="xxx"/>`.

Optionally, the mode can define the names of sensors to be active when the mode is active. This is specified with the `<sensor/>` children elements.

### Mode Events
It is possible to execute custom actions when modes become active or inactive, by means of the optional `<event/>` children elements which must define the "type" attribute. It value is either "entered" or "left" to execute actions when the mode becomes respectively active and inactive.
Actions to execute when event is fired are declared with `<action/>` elements. Action's execution is delegated to Linknx, therefore *the syntax for actions is the same as for Linknx actions*.

# `<alerts/>` Alert Types Definition
This section declares the various types of alerts that can be raised by Homewatcher and the actions to execute on each states of those alerts.

## `<alert/>` Definition of an Alert
This element declares the following attributes:
- name: a string of characters that uniquely identifies the alert.
- persistenceObjectId: the name of the Linknx 1.001 object to use to store the fact that the alert has been active in the past. This object is optional and is used to keep track of alerts even when they have left their 'active' state. This object is put to "on" by Homewatcher when the alert first enters in the "active" state. Then it remains "on" until the object is manually switched off in Linknx. Please note that defining this object is mandatory to benefit from the "resumed" status of the alert. If not defined, when the alert reaches its "paused" state, it goes immediately to the "stopped" one. If not defined and a sensor associated with this alert is triggered in the future, this will be considered a new alert, not the continuation of the previous one.
- inhibitionObjectId: the name of the Linknx 1.001 object to use to prevent the alert from being raised, even if a sensor associated to it gets triggered. This is useful to temporarily deactivate an alert.
