The Measure Platform architecture is organised around three main deployment units: The Measure Platform which manage the collection and computation of measurement and the presentation of this measurement, the analysis platform which regroup measurement analysis tools and finally the Measure Front which regroup measure tools and Platform Agents.
![Measure Platform Architecture](https://img4.hostingpics.net/pics/636429measurearchi1.png)

**Measure Platform**: Central component of this deliverable, the measure platform provides services. It’s composed of four sub-components: The Communication API is remote API which allows the Analysis Platform and Agent to communicate with the Measure Platform. It provides various services like an access to measurements data, the configuration of measures or the ability to manage the scheduling of measure execution. The Collect and Compute Component is in charge of the storage of Measure Definition, the instantiation of Measure, the scheduling of measure execution and organize the measurement's collection and processing. Decision Making Component represents the web application which assures the presentation of measures and collected measure to the end user. Finally, the Platform database is a standard SQL database which manage data in relation with the collect, organisation and presentation of measures. This database is separate of the No SQL databases which ensure the measurement persistence.

**Analysis platform**: As the Measure Platform focus her activity around collecting and calculating measurement in real time, the Analysis Platform will provide long terms analysis and predictive evaluations by working on the history of measures stored in measurement database.

**Measurement database**:  We estimate that a platform in production condition will have to be able to process and save several millions of measurements each day.

**Measure front**: Measure tools on client side which collect data. The executable measure provides a way to collect data in physical world. A measure can be executed on Platform side and collect physically this data through an existing measure tool. A Measure can also be directly executed on client side (a computer close to measured element) by the intermediary of a Platform Agent.

### Technical architecture
The implementation of the decision-making component is based on a technological stack composed of Angular JS and Bootstrap as front end, Spring Boot and an SQL data base as back end. The representation of measures itself is provided by Kibana, a graphical framework which allows the representation of extracted data from an Elasticsearch database as complex charts.

![Measure Platform Architecture](https://img4.hostingpics.net/pics/368648measurearchi2.png)

