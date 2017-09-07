Here are the instructions to perform the evaluation of subscenario 3.3 (some development measures) from the [1st evaluation of MEASURE](https://github.com/ITEA3-Measure/MeasurePlatform/wiki/1st-evaluation-2017). A questionnaire to be filled at the end is also available there.

## Descriptions of the measures
[ClassComplexity](https://github.com/ITEA3-Measure/Measures/wiki/CognitiveComplexity-Measure)

[WeightedClassComplexity](https://github.com/ITEA3-Measure/Measures/wiki/WeightedClassComplexity-measure)

[CpuUsage](https://github.com/ITEA3-Measure/Measures/wiki/CpuUsage-Measure)

[MemoryUsage](https://github.com/ITEA3-Measure/Measures/wiki/MemoryUsage-Measure)

## How to perform the measures
### ClassComplexity (CC) & WeightedClassComplexity (WCC)
To perform WCC, it is needed to execute at least one time the CC measure.
1. fulfil the scope fields:
* URL: The link of the SVN repository of the java project 
* LOGIN: The login of the SVN repository
* PASSWORD: The password associated to the login
2. launch the measure

if you don't have an SVN repository, you can use the Measure SVN. 
### CPUusage & MemoryUsage
To perform the (JVM)CpuUsage and (JVM)MemoryUsage it is necessary to launch them through an Agent. 
1. see how to [deploy an agent](https://github.com/ITEA3-Measure/MeasureAgent/wiki/Quick-Starte-Guide)
2. insert in the measure directory, a directory containing: 
* the jar file
* the MeasureMetadata.xml file
* the directory containing the library of the measure
3. launch the agent 
### Evaluation
[Evaluation link](https://docs.google.com/forms/d/13wngK8QV9W7TeqkKSt78N5icFxSSUD1ZiWwPyz5h5Mo/edit)