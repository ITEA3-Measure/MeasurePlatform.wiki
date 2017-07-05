# Measure Implementation Overview
SMM Measures are implemented in Java.The implementation appears as a jar file which contain a compiled java application developed using services provider by the SMMMeasureApi library.

![](https://img4.hostingpics.net/pics/993923smmdesigner6.png)


A direct Measure is used to collect data in physical world. This kind of measure can be executed on Platform Side on Client Side. To define a Direct Measure, the IDirectMeasure has to be implemented. This interface will be called by the Measure Platform to retrieve the measurements.

```java
Public interface IDirectMeasure {
  public List<Imeasurement> getMeasurement() throws Exception;
  public Map<String,String> getProperties();
}
```

* getMeasurement: Calculate and Return a list of Measurement.
* getProperties: Provide a way for the Measure Platform to communicate properties to DirectMeasure implementation. 

A Derived measure is used to define a combined measure which will calculate new measurements using one or more measurements stored on measure platform. To define a Direct Measure, the IDerivedMeasure has to be implemented. 

```java
Public interface IDerivedMeasure {
 public List<IMeasurement> calculateMeasurement() throws Exception;
 public void addMeasureInput(String reference, String role, IMeasurement value);
 public Map<String,String> getProperties();
}
```

* calculateMeasurement(): Calculate and Return a list of Measurement based on provided measurement inputs.
* addMeasureInput(): Provide a way for the Measure Platform to communicate input measurement into the Derived Measure implementation. 
* getProperties(): Provide a way for the Measure Platform to communicate properties to the Derived Measure implementation.


# Generate a Maven Project from Measure Specification
It is possible to generate an maven implementation project directly form a measure specification in the Modelio project. To generate an implementation project :  

1. Select your Measure in the model explorer [1]
1. Generate the project [2] : Right Click -> SMM Designer -> Generate Measure.
1. The java implementation project has bean generated on the project space of the modelio project.

<img src="https://img4.hostingpics.net/pics/140918smmdesigner7.png" width="500"/>

# Implement the Measure with Eclipse IDE.

### Open the implementation project in Eclipse IDE
The generated implementation project is a maven project. .

In Eclipse, the project can be imported as an existing maven project:
1. File -> Import -> Maven -> Existing Maven Project.
1. Select the directory in which the implementation project has bean generated [1].
1. In the Projects list, select the pom.xml corresptonding to your measure [2].
1. Click on finish to import the project [3].

<img src="https://img4.hostingpics.net/pics/968010smmdesigner8.png" width="400"/>


### Visualise the MetaData.xml file
### Implement the Measure





