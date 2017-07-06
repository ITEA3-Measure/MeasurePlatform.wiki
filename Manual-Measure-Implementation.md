Even if we recommend to use Modelio and his extension dedicated to SMM Modeling, you still have the ability to implement and package manually yours measures.

An SMM Measure is composed of several artefactes : The **java implementation** of the measure as a Jar file ,a **lib folder**  containing the Java libraries unsed by the measure implementation and a **MeasureMetaData.xml file** containing meta-datas related to the measure. In order to implement the measure you will have to provide this three artefactes.

### Java Implementation packaged as jar file

### Meta Data File

### Manual Packaging

The Packaged Measure is a simple ZIP organised as :

- Measure (Folder)
  - MeasureImplementation.jar (Jar file containing the measure implementation)
  - MeasureMetaData.xml (XML file whit measure meta-datas) 
  - lib (Folder)
     - javalibrary1.jar (java library used by the implementation)
     - javalibrary2.jar

![](https://img4.hostingpics.net/pics/905535smmdesigner10.png)
