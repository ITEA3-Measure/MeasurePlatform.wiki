### Connection Using the default User Account
At deployment, the Measure Platform is created with 2 default accounts:

1. **Administrator account**

* Right Type : Platform Administrator
* Login : admin
* Password : admin

2. **User account**
* Right Type : Platform User
* Login : user
* Password : user

You should change the password of this account as soon as possible after platform deployment. For more information related to the User Account management, please refer to the related section in MeasurePlatform documentation.

### Deploy a Measure
In **Measure > Measure Catalogue** menu:
1. Open the Measure Catalogue page
1. Click on the Measure deployment button
1. Select the Measure to upload. You can for example use the **RandomGenerator** toy measure available at this url: https://github.com/ITEA3-Measure/Measures/blob/master/_Examples/RandomGenerator/RandomGenerator.zip
1. Upload the Measure.

![uploadmeasure1.png](https://img4.hostingpics.net/pics/140315uploadmeasure1.png)

The measure **RandomGenerator ** has bean uploaded on the platform.

![uploadmeasure2.png](https://img4.hostingpics.net/pics/413827uploadmeasure2.png)
### Create a New Project

To create a new project:
1. Go to the Project Catalogue page.
1. Click on the Create Project button.
1. Fill the Project name field.
1. Create the project.

![createproject1.png](https://img4.hostingpics.net/pics/187795createproject1.png)

The Project has bean created:

![createproject2.png](https://img4.hostingpics.net/pics/416039createproject2.png)
### Create a Measure Instance
To start to collect measurements related to the project, it is now required to instantiate and configure the uploaded measure.

On **Measure > Measure Instances** page:
1. Go to the Measure Instance page
1. Select your project.
1. Click on **Measure Instance Creation** button
1. Select the measure to instantiate
1. File the Instance Name field
1. Define Measure parameters
1. Configure the automated scheduling of the measure interval of time between 2 execution of the measure (in miliseconds)
1. Create the Measure Instance.

![createinstance1.png](https://img4.hostingpics.net/pics/318427createinstance1.png)

The instance has bean created : 

![createinstance2.png](https://img4.hostingpics.net/pics/443265createinstance2.png)
### Test the Measure

You can now test the execution of the measure:
1. Go to the Measure Instance page.
1. Select the Test Measure button.
1. See the Test result.

![testmeasure1.png](https://img4.hostingpics.net/pics/875197testmeasure1.png)

If the test is a success, you can now schedule the measure execution:
### Schedule the Measure

1. Go to the Measure Instance page.
1. The schedule execution delay has to be parameterized on the measure instance. If this not already done, edit the measure instance to fill this parameter.
1. Activate the scheduling.

![measurescheduling1.png](https://img4.hostingpics.net/pics/915821measurescheduling1.png)

Once activated, the measure collection process can be monitored from the **Platform > Measure Collect** page.

![measurescheduling2.png](https://img4.hostingpics.net/pics/329565measurescheduling2.png)
### Visualize the Measure
1. Go to project catalogue page and select your project.
1. Edit the page layout
1. Create a new Measure visualization
1. Select the measure to visualize
1. Select the type of Graph
1. Select the interval of time of the graph
1. Select the size of the visualization
1. Create the visualization.

![measurevisualisation1.png](https://img4.hostingpics.net/pics/342229displaymeasure1.png)

The visualisation is created: 

![measurevisualisation2.png](https://img4.hostingpics.net/pics/870790displaymeasure2.png)

