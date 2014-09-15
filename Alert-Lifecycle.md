The lifecycle of an alert object is ruled by the schematics below:
![Alert Lifecycle flowchart could not be found.](https://github.com/2franix/homewatcher/wiki/Alert Lifecycle.jpg)

# Details of alert statuses
## Stopped
This is the "off" state of the alert: no alert is raised, no sensor is in prealert state. This state continues until an enabled sensor gets triggered and moves the alert to [Started](#started).

## Started
This state corresponds to the initialization of the alert. One or more sensors are triggered and are running their prealert phase. During this phase, the alert is cancelable by switching to a mode in which the sensor is no more enabled.

This state ends when:
- a sensor reaches the end of its prealert phase. In that case, the alert switches to the [Active](#active) status.
- mode is changed to a mode that does not enable any of the sensors currently in "prealert". The new status is then [Stopped](#stopped).

Note that other sensor may be triggered while the alert is in its started state. In that case, no alert status change occur and no event is raised.

## Active
This state is the true alert phase. The *activated* event is likely to be the best to implement the actions to do when the alert really takes place (trigger a siren, make lights blink, etc).
When the alert gets active, all sensors that were in prealert leave their prealert state immediately to join the alert. In other words, the first sensor that enters alert make all other sensors join the alert.

During this phase, if a sensor is released and triggered again, it resets its alert timer, keeping the alert active.

This state ends when one of the following events occur:
- **all** sensors have reached the end of their alert phase, should they be released or triggered.
- if the "persistent alert" feature is available, the persistent alert object has been switched off by an external source (from a supervisor, from an external script that interacts with Linknx, from a physical device of the installation...)

> Keep in mind that the schematics only shows the *sensor joined* and *sensor left* events that respectively trigger the beginning and the end of the Started status. Those events may be repeated if additional sensors join or leave the alert while it is already active. For instance, if an additional sensor gets triggered, a *sensor joined* event is raised to notify that. As a consequence, these events are not the right ones to implement actions that are expected to be executed only once per alert activation. Use *activated* and *paused* for that.

The Next state is one of:
- [Paused](#paused) if the persistent alert feature is available and the persistent alert object has not been switched off during the [Active](#Active) state.
- [Stopped](#stopped) if the persistent alert feature is unavailable or if the persistent alert object has been switched off during Alert.

## Paused
This state corresponds to a sleeping state of the alert, meaning that it has been fired, has been active for some time and is now in a standby mode because no sensor has been triggered for a while.  
Note that the persistence alert feature must be available -i.e the *persistenceObjectId* attribute of the alert must be set to a valid Linknx object- for the Paused status to be usable. Otherwise, the alert would jump from Active to Stopped. But in both cases, the *paused* event is raised so that it is a convenient event to hook on if you have to undo some symmetric action you did in the *activated* event.

It ends when:
- a sensor gets triggered again. In that case, the alert is resumed and becomes active immediately. There is no initialization phase like during the Started status.
- the persistent alert object is switched off, which has the effect to stop the alert.

# Details of alert events
