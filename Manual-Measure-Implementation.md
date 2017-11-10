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

## MeasureMetaData.xml  

The MetaData.xml file  contains meta-datas related to the SMM Measure:
* Name and description of the Measure
* Type of the Measure
* Unite of the Measure
* List of properties of the measure
* List of references  for Derived Measure (inputs form others measures)

| Element  | Cardianlity |Attribute |  Description|
|----------|-------------|------|------|
| Measure  |1| | The Measure |
| | |name| Name / Id of the Measure|
| | |type| SMM Type of the measure : [DIRECT,COLLECTIVE,RACKING,GRADE,BINARY,COUNTING,ESCALED,RATIO]|
| | |unite| Unite of the Measurement return by the Measure|
| description|1 | | Description of the Measure|
| scopeProperties |* | | A property user to configure the execution of the measure|
|  | |name| Name of the property|
|  | |defaultValue| Default value of the property|
| scopeProperties-description  |1|| Description of the property|
| references |* | |References to inputs required by DErived Measures|
|  |  |measureRef|Name of the required measure|
|  |  |number| Default Number of instance of this input required|
|  |  |expirationDelay|Filter old measurement|
|references-role  |1||Role of the imput in current Measurement. This role allow to identifyseveral instance of the same Measure in a DerivedMeasure.|
---
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<Measure name="RandomBinaryMeasure" type="BINARY" unite="Numeric">
    <description>A Test Measure delivering colculating the sum of random numbers</description>
   <scopeProperties defaultValue="+" name="Operation">
        <description>Applied Operation</description>
    </scopeProperties>
    <references expirationDelay="60000" measureRef="RandomGenerator" number="1">
        <role>RandomNumber A</role>
    </references>
    <references expirationDelay="60000" measureRef="RandomGenerator" number="1">
        <role>RandomNumber B</role>
    </references>
 
</Measure>
```
---

## Product the MetaData.xml  file

The MeasureMetaData.xml file can be generated using JAXB :

---
```java
	public static void main(String[] args) {
		SMMMeasure measure = new SMMMeasure();
		measure.setName("RandomBinaryMeasure");
		measure.setDescription("A Test Measure delivering colculating the sum of random numbers");
		measure.setType(MeasureType.BINARY);
		measure.setUnite(MeasureUnite.Numeric);
		
		
		ScopeProperty minRange = new ScopeProperty();
		minRange.setName("Operation");
		minRange.setDescription("Applied Operation");
		minRange.setDefaultValue("+");
		measure.getScopeProperties().add(minRange);
		
		MeasureReference ref1 = new MeasureReference();
		ref1.setExpirationDelay(new Long(60000));
		ref1.setMeasureRef("RandomGenerator");
		ref1.setNumber(1);	
		ref1.setRole("RandomNumber A");
		
		measure.getReferences().add(ref1);
		
		MeasureReference ref2 = new MeasureReference();
		ref2.setExpirationDelay(new Long(60000));
		ref2.setMeasureRef("RandomGenerator");
		ref2.setNumber(1);	
		ref2.setRole("RandomNumber B");
		
		measure.getReferences().add(ref2);
		
		File xmlTmpFile = File.createTempFile("SMMMeasure", "xml");

		JAXBContext context = JAXBContext.newInstance(SMMMeasure.class);
		Marshaller m = context.createMarshaller();
		m.setProperty(Marshaller.JAXB_FORMATTED_OUTPUT, Boolean.TRUE);
		m.marshal(measure, xmlTmpFile);
	}
```
---
# Manual Packaging

The Packaged Measure is a simple ZIP organised as :

- Measure (Folder)
  - MeasureImplementation.jar (Jar file containing the measure implementation)
  - MeasureMetaData.xml (XML file whit measure meta-datas) 
  - lib (Folder)
     - javalibrary1.jar (java library used by the implementation)
     - javalibrary2.jar

![](https://img4.hostingpics.net/pics/905535smmdesigner10.png)
