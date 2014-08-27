#<a name="Configuration"/>Configuration
## modesRepository
  
Xml tag name: `<modes/>`  
type: [ModesRepository](#ModesRepository)  
## alerts
  
Xml tag name: `<alert/>`  
type: [Alert](#Alert)  
## sensorsAndClasses
  
Xml tag name: `<sensor/>`  
type: [Sensor](#Sensor)  
## servicesRepository
  
Xml tag name: `<services/>`  
type: [ServicesRepository](#ServicesRepository)  

#<a name="ModesRepository"/>ModesRepository
## objectId
  
Xml tag name: `<objectId/>`  
type: str  
## modes
  
Xml tag name: `<mode/>`  
type: [Mode](#Mode)  

#<a name="Mode"/>Mode
## name
  
Xml tag name: `<name/>`  
type: str  
## value
  
Xml tag name: `<value/>`  
type: int  
## sensorNames
  
Xml tag name: `<sensor/>`  
type: str  
## events
  
Xml tag name: `<event/>`  
type: [ModeEvent](#ModeEvent)  

#<a name="ModeEvent"/>ModeEvent
## type
  
Xml tag name: `<type/>`  
type: str  
## actions
  
Xml tag name: `<action/>`  
type: [Action](#Action)  

#<a name="Action"/>Action
## type
  
Xml tag name: `<type/>`  
type: str  
## to
  
Xml tag name: `<to/>`  
type: str  
## subject
  
Xml tag name: `<subject/>`  
type: str  
## text
  
Xml tag name: `<text/>`  
type: str  

#<a name="Alert"/>Alert
## name
  
Xml tag name: `<name/>`  
type: str  
## persistenceObjectId
  
Xml tag name: `<persistenceObjectId/>`  
type: str  
## inhibitionObjectId
  
Xml tag name: `<inhibitionObjectId/>`  
type: str  
## events
  
Xml tag name: `<event/>`  
type: [AlertEvent](#AlertEvent)  

#<a name="AlertEvent"/>AlertEvent
## type
  
Xml tag name: `<type/>`  
type: str  
## actions
  
Xml tag name: `<action/>`  
type: [Action](#Action)  

#<a name="Sensor"/>Sensor
## name
  
Xml tag name: `<name/>`  
type: str  
## type
  
Xml tag name: `<type/>`  
type: str  
## isClass
  
Xml tag name: `<isClass/>`  
type: bool  
## alertName
  
Xml tag name: `<alert/>`  
type: str  
## enabledObjectId
  
Xml tag name: `<enabledObjectId/>`  
type: str  
## watchedObjectId
  
Xml tag name: `<watchedObjectId/>`  
type: str  
## activationDelay
  
Xml tag name: `<activationDelay/>`  
type: [ModeDependentValue](#ModeDependentValue)  
## prealertTimeout
  
Xml tag name: `<prealertTimeout/>`  
type: [ModeDependentValue](#ModeDependentValue)  
## postalertTimeout
  
Xml tag name: `<postalertTimeout/>`  
type: [ModeDependentValue](#ModeDependentValue)  
## activationCriterion
  
Xml tag name: `<activationCriterion/>`  
type: [ActivationCriterion](#ActivationCriterion)  
## triggerValue
  
Xml tag name: `<triggerValue/>`  
type: bool  
## lowerBound
  
Xml tag name: `<lowerBound/>`  
type: float  
## upperBound
  
Xml tag name: `<upperBound/>`  
type: float  
## hysteresis
  
Xml tag name: `<hysteresis/>`  
type: float  
## description
  
Xml tag name: `<description/>`  
type: str  
## persistenceObjectId
  
Xml tag name: `<persistenceObjectId/>`  
type: str  
## baseURL
  
Xml tag name: `<baseURL/>`  
type: str  

#<a name="ModeDependentValue"/>ModeDependentValue
## values
  
Xml tag name: `<value/>`  
type: [Value](#Value)  

#<a name="Value"/>Value
## value
  
Xml tag name: `<value/>`  
type: float  
## modeName
  
Xml tag name: `<mode/>`  
type: str  

#<a name="ActivationCriterion"/>ActivationCriterion
 Describes the rule that determine whether a sensor that is involved in a mode can be activated or if its activation should be deferred. 
## type
  
Xml tag name: `<type/>`  
type: str  
Accepted Values: ['sensor', 'and', 'or']  
## sensorName
  
Xml tag name: `<sensor/>`  
type: str  
## whenTriggered
  
Xml tag name: `<whenTriggered/>`  
type: bool  
## children
  
Xml tag name: `<activationCriterion/>`  
type: [ActivationCriterion](#ActivationCriterion)  

#<a name="ServicesRepository"/>ServicesRepository
## linknx
  
Xml tag name: `<linknx/>`  
type: [LinknxService](#LinknxService)  
## daemon
  
Xml tag name: `<daemon/>`  
type: [PyknxService](#PyknxService)  

#<a name="LinknxService"/>LinknxService
## host
  
Xml tag name: `<host/>`  
type: str  
## port
  
Xml tag name: `<port/>`  
type: int  

#<a name="PyknxService"/>PyknxService
Represents the configuration for the communication with the hosting Pyknx daemon.

    The Pyknx daemon is the underlying process for Homewatcher that handles the communication with the Linknx daemon.
    
## host
  
Xml tag name: `<host/>`  
type: str  
## port
  
Xml tag name: `<port/>`  
type: int  

