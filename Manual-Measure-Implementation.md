Even if we recommend to use Modelio and his extension dedicated to SMM Modeling, you still have the ability to implement and package manually yours measures.

An SMM Measure is composed of several artefactes : The **java implementation** of the measure as a Jar file ,a **lib folder**  containing the Java libraries unsed by the measure implementation and a **MeasureMetaData.xml file** containing meta-datas related to the measure. In order to implement the measure you will have to provide this three artefactes.

# Java Implementation packaged as jar file

### Java Measure Project Template

* Create Manualy a new Java Project
You can create manualy a new Standard Java 8 project to implement your measure.To implement a valide measure you will have to integrate the 0.2.08 version of SMMMeasureApi library in your project (https://github.com/ITEA3-Measure/SMMMeasureApi)

The library is also available as Maven dependency :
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
    <version>0.2.08</version>
  </dependency>	
</dependencies>
```
* Use an Existing project Template
To start the implementation of a new measure, you can start form a maven project template available at this adress : https://github.com/ITEA3-Measure/Measures/tree/master/TemplateMeasure

### Implement the Measure

To implement the measure,you will have the complite the DirectMeasureImpl / DerivedMeasureImpl java class generated from Modelio project.

* [Direct Measure](https://github.com/ITEA3-Measure/SMMMeasureApi/wiki/Direct-Measure)
* [Derived Measure](https://github.com/ITEA3-Measure/SMMMeasureApi/wiki/Derived-Measure)
* [Measurements](https://github.com/ITEA3-Measure/SMMMeasureApi/wiki/Measurements)
* [Measure Properties](https://github.com/ITEA3-Measure/SMMMeasureApi/wiki/Measure-Properties)

### Build the Measure

Measures implementation are integrated as a Jar file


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
