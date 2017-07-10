### Which Measures can be visualise using the integrated visualisation interface.

The Measure platform provide a simple and direc way to create a visualisation related to an instanciated measure. In the current version of the platform,we have the hability to create visualisation for measures which return a simple data type. This point will be improved in the future version of the platform.

A simple visualisation can be created if and only if :

1. The Measure Data Type extend the _IntegerMeasurement_ data type.
1. The Measure Data type contained two attribute : 

* The **_value_** attribute (numeric) which corresponding to the data to visualise.
* the **_postDate_** attribute which corresponding to the Date of the measurement.

[To create a visualisation of more complex measure, in this firest version of the platform, you will have to user the Visualization Builder interface provider by kibana.](https://github.com/ITEA3-Measure/MeasurePlatform/wiki/Visualise-Complex-Measure)

### Create a Visualisation

A visaulisation can be added : 
* on Project Overview Viginet
* on Project Main Page
* on Phase Overview Viginet
* on Dashboard tab

1. Edit the layout of the page which you want to update
<img src="https://img4.hostingpics.net/pics/725398smmdesigner14.png" width="400"/>

2. Click on the Visualisation placeholder.
<img src="https://img4.hostingpics.net/pics/415509smmdesigner15.png" width="400"/>

3. Configure the new Visualisation
<img src="https://img4.hostingpics.net/pics/517008smmdesigner16.png" width="400"/>

[1] : In Mode Standard

[2] : Select the Measure Instance to visualise

[3] : Select the Type of graphic

[4] : Select the displayed perode of time

[5] : Select the size of the visualisation

[6] : Indiquate if this graphic will be automaticly refreshed

[7] : Add a name and /or a description for this visualisation
 


