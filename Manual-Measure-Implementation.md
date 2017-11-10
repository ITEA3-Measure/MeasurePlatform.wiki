Even if we recommend to use Modelio and his extension dedicated to SMM modeling, you still have the possibility to implement and package manually your measures.

An SMM Measure is composed of several artefactes: The **java implementation** of the measure as a jar file, a **lib folder**  containing the Java libraries used by the measure implementation and a **MeasureMetaData.xml file** containing meta-data related to the measure.In order to implement the measure you will have to provide these three artefactes. 

This files as to be packaged as a zip file.



# Java implementation packaged as jar file

### Java Measure Project Template

* Create manually a new Java project
You can create manually a new Standard Java 8 project to implement your measure. To implement a valid measure you will have to integrate the 0.2.08 version of SMMMeasureApi library in your project (https://github.com/ITEA3-Measure/SMMMeasureApi)

The library is also available as a Maven dependency:
```xml
<repositories>
  <repository>
    <id>Modelio</id>
    <url>http://repository.modelio.org/</url>
  </repository>
</repositories>
<dependencies>
  <dependency>
    <groupId>org.measure.smmmeasure.api</groupId>
    <artifactId>SMMMeasureApi</artifactId>
    <version>0.6.00</version>
  </dependency>	
</dependencies>
```
* Use an existing project template
To start the implementation of a new measure, you can start form a Maven project template available at this address: https://github.com/ITEA3-Measure/Measures/tree/master/_Examples/TemplateMeasure

### Implement the measure

To implement the measure, you will have the complete the DirectMeasureImpl / DerivedMeasureImpl Java class generated from the Modelio project.

* [Direct Measure](https://github.com/ITEA3-Measure/SMMMeasureApi/wiki/Direct-Measure)
* [Derived Measure](https://github.com/ITEA3-Measure/SMMMeasureApi/wiki/Derived-Measure)
* [Measurements](https://github.com/ITEA3-Measure/SMMMeasureApi/wiki/Measurements)
* [Measure Properties](https://github.com/ITEA3-Measure/SMMMeasureApi/wiki/Measure-Properties)

### Build the measure

the implementation of a measure is integrated as a jar file.


# Meta Data File

# Manual Packaging

The Packaged Measure is a simple ZIP organised as :

- Measure (Folder)
  - MeasureImplementation.jar (Jar file containing the measure implementation)
  - MeasureMetaData.xml (XML file whit measure meta-datas) 
  - lib (Folder)
     - javalibrary1.jar (java library used by the implementation)
     - javalibrary2.jar

![](https://img4.hostingpics.net/pics/905535smmdesigner10.png)
