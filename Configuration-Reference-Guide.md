#<a name="Configuration"/>Configuration
## modesRepository

Xml tag names: ['<modes/>']

type: [ModesRepository](#ModesRepository)

## alerts

Xml tag names: ['<alert/>']

type: [Alert](#Alert)

## sensorsAndClasses

Xml tag names: ['<sensor/>']

type: [Sensor](#Sensor)

## servicesRepository

Xml tag names: ['<services/>']

type: [ServicesRepository](#ServicesRepository)


#<a name="ModesRepository"/>ModesRepository
## objectId

Xml tag names: ['<objectId/>']

type: str

## modes

Xml tag names: ['<mode/>']

type: [Mode](#Mode)


#<a name="Mode"/>Mode
## name

Xml tag names: ['<name/>']

type: str

## value

Xml tag names: ['<value/>']

type: int

## sensorNames

Xml tag names: ['<sensor/>']

type: str

## events

Xml tag names: ['<event/>']

type: [ModeEvent](#ModeEvent)


#<a name="ModeEvent"/>ModeEvent
## type

Xml tag names: ['<type/>']

type: str

## actions

Xml tag names: ['<action/>']

type: [Action](#Action)


#<a name="Action"/>Action
## type

Xml tag names: ['<type/>']

type: str

## to

Xml tag names: ['<to/>']

type: str

## subject

Xml tag names: ['<subject/>']

type: str

## text

Xml tag names: ['<text/>']

type: str


#<a name="Alert"/>Alert
## name

Xml tag names: ['<name/>']

type: str

## persistenceObjectId

Xml tag names: ['<persistenceObjectId/>']

type: str

## inhibitionObjectId

Xml tag names: ['<inhibitionObjectId/>']

type: str

## events

Xml tag names: ['<event/>']

type: [AlertEvent](#AlertEvent)


#<a name="AlertEvent"/>AlertEvent
## type

Xml tag names: ['<type/>']

type: str

## actions

Xml tag names: ['<action/>']

type: [Action](#Action)


#<a name="Sensor"/>Sensor
## name

Xml tag names: ['<name/>']

type: str

## type

Xml tag names: ['<type/>']

type: str

## isClass

Xml tag names: ['<isClass/>']

type: bool

## alertName

Xml tag names: ['<alert/>']

type: str

## enabledObjectId

Xml tag names: ['<enabledObjectId/>']

type: str

## watchedObjectId

Xml tag names: ['<watchedObjectId/>']

type: str

## activationDelay

Xml tag names: ['<activationDelay/>']

type: [ModeDependentValue](#ModeDependentValue)

## prealertTimeout

Xml tag names: ['<prealertTimeout/>']

type: [ModeDependentValue](#ModeDependentValue)

## postalertTimeout

Xml tag names: ['<postalertTimeout/>']

type: [ModeDependentValue](#ModeDependentValue)

## activationCriterion

Xml tag names: ['<activationCriterion/>']

type: [ActivationCriterion](#ActivationCriterion)

## triggerValue

Xml tag names: ['<triggerValue/>']

type: bool

## lowerBound

Xml tag names: ['<lowerBound/>']

type: float

## upperBound

Xml tag names: ['<upperBound/>']

type: float

## hysteresis

Xml tag names: ['<hysteresis/>']

type: float

## description

Xml tag names: ['<description/>']

type: str

## persistenceObjectId

Xml tag names: ['<persistenceObjectId/>']

type: str

## baseURL

Xml tag names: ['<baseURL/>']

type: str


#<a name="ModeDependentValue"/>ModeDependentValue
## values

Xml tag names: ['<value/>']

type: [Value](#Value)


#<a name="Value"/>Value
## value

Xml tag names: ['<value/>']

type: float

## modeName

Xml tag names: ['<mode/>']

type: str


#<a name="ActivationCriterion"/>ActivationCriterion
 Describes the rule that determine whether a sensor that is involved in a mode can be activated or if its activation should be deferred. 
## type

Xml tag names: ['<type/>']

type: str

## sensorName

Xml tag names: ['<sensor/>']

type: str

## whenTriggered

Xml tag names: ['<whenTriggered/>']

type: bool

## children

Xml tag names: ['<activationCriterion/>']

type: [ActivationCriterion](#ActivationCriterion)


#<a name="ServicesRepository"/>ServicesRepository
## linknx

Xml tag names: ['<linknx/>']

type: [LinknxService](#LinknxService)

## daemon

Xml tag names: ['<daemon/>']

type: [PyknxService](#PyknxService)


#<a name="LinknxService"/>LinknxService
## host

Xml tag names: ['<host/>']

type: str

## port

Xml tag names: ['<port/>']

type: int


#<a name="PyknxService"/>PyknxService
Represents the configuration for the communication with the hosting Pyknx daemon.

    The Pyknx daemon is the underlying process for Homewatcher that handles the communication with the Linknx daemon.
    
## host

Xml tag names: ['<host/>']

type: str

## port

Xml tag names: ['<port/>']

type: int


