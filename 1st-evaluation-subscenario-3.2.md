# EMIT (version 1.2)

EMIT is a set of libraries, web services and web application that make possible to manage MQTT clients that publish measure-based messages to MQTT brokers. There exists 2 requirements for such EMIT-compatible MQTT clients:

1. MQTT clients should publish only a double number that stands for a measurement as MQTT message payloads. 
2. MQTT clients should publish "_instrument name_/_feature name_" as MQTT message topics where _instrument name_ defines the name of the device that provides such measurements and _feature name_ is one of the measures such instruments provides. 

Moreover, EMIT makes mandatory to relate instrument features to SMM-compatible measures.

The evaluation will focus on the following use cases:

## 1. Browsing and Visualizing Measurements

The first use case available as _user_ that has to be evaluated consists in the _home_ page and the navigation 
from a list of instruments to a single measurement as follows:
1. select an instrument and the list of its features appears,
2. select a features and the list of its measurements appears,
3. select a measurement and its time-series appears as a line chart.

## 2. Managing MQTT Publishers

The second use case consists in the _monitoring_ menu and its sub-items _measures_, _instruments_, 
_features_ and _dashboard_ and is available for _administrators_ only. 
* The _measure_ use case consists in editing (i.e. creating, 
retrieving, updating, deleting) measures by filling the measure name and its unit of measure. 
* The _instruments_ use case consists in editing instruments by filling the MQTT broker IP address as the instrument URI and the instrument name.
* The _feature_ use case consists in selecting an instrument among the list of instruments and then editing its features mainly by filling the feature name and selecting its corresponding measure.
* The _dashboard_ use case consists in selecting an instrument among the list of instruments and then starting or stopping a feature i.e. in subscribing or unsubscribing to the topic made of the instrument name and the feature name to the MQTT broker identified by the instrument URI.

## 3. Simulating MQTT Publishers

The _emulating_ menu consists in a single use case that allows _administrators_ to define and launch fake MQTT publishers such that they publish randomly generated values as true MQTT publishers do. Creating a fake MQTT publisher requires to register a MQTT broker URI. It also requires to register then the instrument name and the feature name for the MQTT message topic. It requires to specify the inf and sup bounds of the randomly generated values as well as the delay between two message emissions.

## 4. Connecting with MEASURE Platform

The last use case consists in:
* retrieving the Emit Power Usage measure on the GitHub repository of the MEASURE project,
* compiling and packaging it,
* uploading it into the measure catalog,
* instantiating and testing it.

## References

* Emit Presentation: https://www.slideshare.net/secret/fTvX5GGC6tcj7G
* Emit Instance: http://emit.icam.fr (username: _user_ or _admin_, password: _itea3measure_)
* Emit Repository on GitHub: https://github.com/jeromerocheteau/emit
* Emit Power Usage measure on GitHub: https://github.com/ITEA3-Measure/Measures/tree/master/EmitPowerUsage
