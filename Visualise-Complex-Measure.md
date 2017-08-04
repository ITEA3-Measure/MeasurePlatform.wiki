If the simple visualisation interface integrated to the Measure Platform is not enough to create the expected measure visualization, you have always the possibility to use Kibana's user interface to create the needed visualisation.

In this page, we will not present all the possibilities provided by Kibana. For more details, please refer to Kibana documentation: https://www.elastic.co/guide/en/kibana/current/index.html

# Filter data related to a specific Measure

A key issue to create a Kibana visualisation associated to a specific measure is to select the data related to this measure.

1. **Select the "measure" index**. All measurements data stored by the platform are saved under this index.

<img src="https://img4.hostingpics.net/pics/890202kibana1.png" width="400"/>

2. **Filter data related to a speicif measure. In the Filter bar, filter data by her type.**

`ex :_type:"MyMeasureName"`

<img src="https://img4.hostingpics.net/pics/115733kibana2.png" width="400"/>

# Change Time frame of the visualisation
To change the period of time represented by the graphic, open the Time menu and select the desired time frame: 

<img src="https://img4.hostingpics.net/pics/826381kibana4.png" width="400"/>

# Integrate the visualisation into the Measure Platform

**Create the visualisation in Kibana UI**

1. **Copy the URL of the Kibana visualisation:** open the **Share** menu and copy the Embedded iframe URL.

<img src="https://img4.hostingpics.net/pics/473446kibana3.png" width="400"/>

**Register the URL on the Measure Platform**

2. Edit the layout of the page that you want to update
<img src="https://img4.hostingpics.net/pics/725398smmdesigner14.png" width="400"/>

3. Click on the Visualisation placeholder.
<img src="https://img4.hostingpics.net/pics/415509smmdesigner15.png" width="400"/>

4. Configure the new Visualisation
<img src="https://img4.hostingpics.net/pics/124099kibana5.png" width="400"/>

[1] : Select the **Manual** mode

[2] : Copy the Embedded iframe URL

[3] : Add a name and /or a description for this visualisation.

