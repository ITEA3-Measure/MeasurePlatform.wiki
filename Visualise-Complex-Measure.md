If the simple visualisation interface integrated to the measure platform is not enough to create the expected measure visualization , you have alwayse the ability to user the kibana user interface to create this visulaisation.

In this page, we will not present all the possibilities provided by Kybana.For mode details , please refert to the kibana documentation : https://www.elastic.co/guide/en/kibana/current/index.html

# Filter data related to a specific Measure

A key issue to create a Kibana visualisation associate to a specific measure is to select the datas reated to this measure.

1. **Select the "measure" index**. All measurements data stors by the platform are savde under this index.

<img src="https://img4.hostingpics.net/pics/890202kibana1.png" width="400"/>

2. **Filter data related to a speicif measure. In the Filter bar, filter data by her type.**

`ex :_type:"MyMeasureName"`

<img src="https://img4.hostingpics.net/pics/115733kibana2.png" width="400"/>

# Change Time frame of the visualisation
To change the periode of time represented by the graphic, open the Time menu  and select the desired time frame : 

<img src="https://img4.hostingpics.net/pics/826381kibana4.png" width="400"/>

# Integrate the visualisation into the Measure Paltform

**Create the visualisation in Kibana UI**

1. **Coppy the URL of the kibana visualisation :** open the **Share** menu and coppy the Embedded iframe URL.

<img src="https://img4.hostingpics.net/pics/473446kibana3.png" width="400"/>

**Register the URL on the MeasurePlatform**

2. Edit the layout of the page which you want to update
<img src="https://img4.hostingpics.net/pics/725398smmdesigner14.png" width="400"/>

3. Click on the Visualisation placeholder.
<img src="https://img4.hostingpics.net/pics/415509smmdesigner15.png" width="400"/>

4. Configure the new Visualisation
<img src="https://img4.hostingpics.net/pics/124099kibana5.png" width="400"/>

[1] : Select the **Manual** mode

[2] : Coppy the Embedded iframe URL

[3] : Add a name and /or a description for this visualisation.

