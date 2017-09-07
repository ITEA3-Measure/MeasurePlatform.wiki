The Measure Platform architecture is organised around three main deployment units: The Measure Platform which manage the collection and computation of measurement and the presentation of the measurements, the analysis platform which groups measurement analysis tools and finally the Measure Front which contains measure tools and Platform Agents.
![Measure Platform Architecture](https://img4.hostingpics.net/pics/636429measurearchi1.png)

**Measure Platform**: The central component of the architecture, the Measure Platform provide services. It is composed of four subcomponents: 
* The Communication API is a remote API which allows the Analysis Platform and Agents to communicate with the Measure Platform. It provides various services such as: access to measurements data, the configuration of measures, or the ability to manage the scheduling of measure execution. 
* The Collect and Compute Component is in charge of the storage of measure definitions, the instantiations of measures, the scheduling of measure executions and the organization of the measurement's collection and processing. 
* The Decision Making Component represents the web application which provides the presentation of measures and collected measures to the end user. 
* Finally, the platform database is a standard SQL database that manages data in relation with the collection, organisation and presentation of measures. This database is separate of the NoSQL databases that provide the measurement persistence.

**Analysis platform**: As the Measure Platform focuses its activity around collecting and calculating measurement in real time, the Analysis Platform will provide long terms analysis and predictive evaluations by working on the history of measures stored in measurement database.

**Measurement database**:  We estimate that a platform in production condition will have to be able to process and save several millions of measurements each day.

**Measure front**: This component contains measurement tools on the client side which collect data. An executable measure provides a way to collect data in the physical world. A measure can be executed on the platform side and collects physically this data through an existing measure tool. A measure can also be directly executed on client side (a computer close to the measured element) through a Platform Agent.

### Technical architecture
The implementation of the decision-making component is based on a technological stack composed of AngularJS and Bootstrap as frontend, Spring Boot and an SQL data base as backend. The representation of measures themselves is provided by Kibana, a graphical framework that allows the representation as complex charts of the data extracted from an Elasticsearch database.

![Measure Platform Architecture](https://img4.hostingpics.net/pics/368648measurearchi2.png)

