# The SMM Measure

A SMM Measure is a small and independent software component which allows retrieving or calculates Measurement. The implementation of a measure is based on a library developed in parallel of the Measure Platform: the “SMMMeasureApi”. We identify two main kind of measures : the Direct Measures and the Derived Measures.

* A Direct Measure is used to collect data in physical world. This kind of measure can be executed on Platform Side on Client Side. To define a Direct Measure, the IDirectMeasure has to be implemented. This interface will be called by the Measure Platform to retrieve the measurements.

* A Derived Measure is used to define a combined measure which will calculate new measurements using one or more measurements stored on measure platform. To define a Direct Measure, the IDerivedMeasure has to be implemented. 

In this section, we will describe how to specify,impelemnt and package a new measure which will be deployed on the measure platform. The Modelio Modeling tool can be used to facilitate the specification, implementation and packaging of measures but it is also possible to implements the measure manualy.


# Implement an SMM Measure

In SMM, direct and calculated measures definitions are associated with an Operation which represents the implementation of the measure. These operations can be expressed in natural language or may contain executable code. In order to be able to collect direct measures and to execute calculated measure, we have to choose a common executable language. For now, we plan to use Java.

An SMM Measure is a Zip file containing :
* a **jar file** : The java implementation of the measure 
* a **lib folder** :  Java libraries unsed by the measure implementation
* a **MetaData.xml file** : Metadata related to the measure 

In the foloing topics, we will see how to produce this differents artefacts. Please note that if you chouse to use Modelo to implement your measures the MetaData.xml file will be automaticly generate form the measure specification model.


* [Measure Implementation using Modelio Modeling tool](https://github.com/ITEA3-Measure/MeasurePlatform/wiki/Measure-Implementation-Modelio)
    * [Measure Specification with Modelio](https://github.com/ITEA3-Measure/MeasurePlatform/wiki/Measure-Specification)
    * [Measure-Implementation](https://github.com/ITEA3-Measure/MeasurePlatform/wiki/Measure-Implementation)
    * [Measure Packaging](https://github.com/ITEA3-Measure/MeasurePlatform/wiki/Measure-Packaging)
* [Manual Measure Implementation and Packaging](https://github.com/ITEA3-Measure/MeasurePlatform/wiki/Manual-Measure-Implementation)



