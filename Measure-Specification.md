### SMM Specification Organization

* **Create an SMM Model** : 

1. Select the root Package in the Explorer
1. Right Clic -> SMM Designer -> SMM Model

* **Create a Library** : The SMM model is composed of Libraries [3]. Each library contains some categories [4].  A library allows organizing measures related to the same domain hierarchy. In this example, libraries are organized around phases of the software development process. 

![smmdesigner1.png](https://img4.hostingpics.net/pics/136881smmdesigner1.png)

1. Select the SMM Model
1. Right Clic -> SMM Designer -> Measure Library

* **Create a category** : They are used to group in the same context related measures. As example, if a Collective Measure is defined, which aggregates data of a direct measure, it is convenient to define these two measures in the same category.The Library diagram, [1] provides graphical tools to create a new Category [2].

![smmdesigner2.png](https://img4.hostingpics.net/pics/336492smmdesigner2.png)

1. Select the Measure Library
1. Right Clic -> SMM Designer -> Measure Category

The category diagram will allow required to model the relations between these measures and other measures. Direct Measures and Named measures are the only measures that do not depend on other measures. The number and kind of relation required depend on the type of the measure.

### Create a new Measure

To create a new Measure, open the Category Diagram [1] and create the desired measure [2].

![smmdesigner4.png](https://img4.hostingpics.net/pics/336492smmdesigner2.png)

### Specify Depndency between Measures

Once created, it required to model the relations between this measures and others measures. Direct Measures and Named measures are the only measures that are not dependents of others measures.

You can define relations between measures which are not model in the same category. To do that, you have to drop the external measure (from the explorer into the current category diagram).

### Specify Measure Unite

The Measure Unite is the Data Model of the Measure. It represent the structure of datas returned by the Measure.

<img src="https://img4.hostingpics.net/pics/377518smmdesigner4.png" width="500"/>

To specify the Measure Unite :
1. Open the Measure diagram [1]
1. Create a new Unit of Measure  [2]
1. Create a Link unite between the measure and the Uite [3]
1. Add attributes under the Unite
 * Select the Unite
 * Richt Click -> Create element -> Attribute [4]

### Specify Measure Scope




### Add Measure description

In order to specify the description of each measure, scope and Units. The element to describe [1] must be selected and the Note View [2] must be used to include the content in the associated Description field [3].To add others information that will not be integrated in generated document, you can use another note of type Comment. Create a new note [4] and select the Comment type.

<img src="https://img4.hostingpics.net/pics/586511smmdesigner3.png" width="500"/>
