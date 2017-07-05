Measures are specified using the Structured Metrics Meta-model (SMM) standard , a publicly available specification from the Object Management Group (OMG).

The Modelio modeling tool supports the Structured Metrics-model standard. This specification defines a meta-model for representing measurement information related to any model structured information with an initial focus on software, its operation, and its design. Referred to as the Structured Metrics Meta-model (SMM), this specification is an extensible meta-model for exchanging both measures and measurement information concerning artifacts contained or expressed by structured models, such as MOF. It can be obtained from the official website, namely https://www.modelio.org/downloads/download-modelio.html.

* Project Organization

The SMM model is composed of Libraries, as shown in “[3]” of Figure 14. Each library contains some categories, as shown in “[4]”.  A library allows organizing measures related to the same domain hierarchy. In this example, libraries are organized around phases of the software development process. 

![smmdesigner1]()

* Measures’ Categories

Categories are used to group in the same context related measures. As example, if a Collective Measure is defined, which aggregates data of a direct measure, it is convenient to define these two measures in the same category.
The Library diagram, shown in “[1]” of Figure 15 provides graphical tools to create a new Category, we shown in “[2]”.

