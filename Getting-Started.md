This section shows what the Simulation Tool looks like from the users' point of view, and provides a quick description on how to use it in combination with GreatSPN.

##  UML Modelling
First, it is worth to recall that the modeling phase is done using Papyrus. Since there exists extensive documentation on how to use this tool to create profiled UML models, we will not provide details on the usage of this specific tool.
Next figure shows a general view of the Papyrus modeling perspective. 
On the left of the figure, the different explorers (`Project Explorer`, `Model Explorer` and `Outline`) are shown. 
The rest of the figure shows the `Model Editor` and the `Properties` view.
The model itself is depicted in the canvas of the `Model Editor`. 

![General view of the `Papyrus` modeling perspective in Eclipse/DICE-IDE](https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0000.png)

###  MARTE Profiling
Profiles, stereotypes and tagged values are defined using the `Properties` view (`Profile`tab).
The following images show in the `Properties` view some tagged values that are applied to some model elements. Specifically:

* The first figure shows the `inserDB` element, stereotyped as `GaStep`, and its `host demand` tagged value. The latter defined as `(expr=$timeAdd,unit=ms,statQ=mean,source=est)`, where `$timeAdd` is an input parameter representing a `mean` time duration in milliseconds `ms`.

![`Host demand` tagged value of the `insertDB` element, stereotyped as `GaStep`](https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0001.png)

* The second figure shows the the selected control flow, stereotyped as `GaStep`, and its `prob` tagged value. The latter is defined as `(expr=1-$probActLoop)`, where `$probActLoop` is an input parameter.
  
![`Prob` tagged value of  the selected control flow, stereotyped as `GaStep`](https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0002.png)

 
* The third figure shows  the `start` element (the initial node), stereotyped as `GaWorkloadEvent`, and its `pattern` tagged value.
The latter is defined as `open=(arrivalRate=(expr=$arrRate,unit=Hz,statQ=mean,source=est))`, that is an open workload characterized by
a `mean` arrival rate input parameter (`$arrRate`), where the rate unit is `Hz`. 

![`Pattern` tagged value of the `start` node, stereotyped as `GaWorkloadEvent`](https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0003.png)


Tagged values are specified in Papyrus-MARTE using the so-called _Value Specification Language_. 
As already seen in the previous figures, we can specify model input parameters (`$timeAdd`, `$probActLoop` and `$arrRate`) that will be set to actual values in the simulation configuration step (next section).


## Performance analysis 
A SSH connection to the simulation server must be provided before launching the simulation. The simulation server hosts the GreatSPN tool, which is in charge of computing the performance metrics selected by the user. The SSH connection is configured in Eclipse - Preferences - Simulation Tools - SSH connection. 

### Simulation configuration
The first step to be carried out is to set the configuration for the simulation experiments.
Therefore, we need to open the  `Run Configurations...` window for this purpose either by clicking the `clock` button (red marked in the figure below) or by selecting the `Run as -> Run Configurations...` option from the contextual
menu associated to the UML model (`Project Explorer` view).

![Open the `Run Configurations\ldots} window](https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0004.png)


First, we show how a new `launch configuration` -- which controls a `Simulation process` -- is created from scratch, while the second figure shows what the `Simulator GUI (Configurator module)` looks like.

![Create a new `Simulation -- launch configuration}](https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0006.png)


![The `Run Configurations` window showing the `Simulator GUI (Configurator module)`](https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0008.png)


It is possible to directly create a new `launch configuration` from an existing model using the contextual menu shown in the following figure.

![Create a new `Simulation -- launch configuration` from a workspace model](https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0004.png)

The pre-configured launch configuration that is created is shown in the next figure. It includes the information of the model that will be analysed.

![A newly created `Simulation -- launch configuration` with the initial values](https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0009.png)

As it can be seen in the previous image, the `launch configuration` is initialized with the input model. This model is analysed searching for variables that need to be initialized. The table shown at the bottom of that figure is then used to customize the variables' values.

![A `Simulation -- launch configuration` ready to be executed](https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0010.png)

In the previus picture, we show a `launch configuration` ready to be executed. In this case, all the intermediate files will be saved in the workspace. This is, however, only an option since all the intermediate transformation steps are executed in a transparent way. Once the user clicks on the `Run` button, the simulation starts.

The simulation can be tracked and controlled using the `Debug` perspective as shown in the next figure. In the figure, two key `views` can be identified: the `Debug` view and the `Console` view. The former shows information about the `Simulation process` (identifier, state, exit value, etc.); while the latter shows the messages that the simulation process dumps into the standard out and the standard error streams. In the case of `GreatSPN`, these messages allow to monitor the accuracy achieved by the running process and the number of simulation steps that have been already performed. If an error happens during the process of simulation, it will be notified in the `Console` view.


![Running a simulation in the `Debug` perspective](https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0017.png)

As the following image shows, it is also possible to stop the simulation process at any moment by using the `Stop` button of the GUI.

![Detail of the stop button, which force terminates a simulation](https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0013.png)

When the simulation finishes, the user can still access the simulation console and the simulation process information (until he/she cleans the `Debug` view using the corresponding button ![Detail of the stop button, which force terminates a simulation](https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0014.png) ).

As the next image shows, the simulation process has finished correctly (exit value is 0).

![A finished simulation in the Debug perspective](https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0018.png)

Form the `Debug` view is also possible to open a window with the simulation process properties. The next screenshot shows the properties of an example simulation. In this screenshot we can observe relevant data such as date/time in which the process was launched, process id, and raw results of the simulation.

![Properties of a finished simulation](https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0015.png)

The last image shows the normal workspace perspective once the simulation has finished. As it can be observed, in the `Test/temp` folder a set of files have been created. These are the intermediate files we previously choose to save in the workspace. These files are:
  * dump.pnconfig --- The configuration model.
  This file is automatically generated by the `Configuration` module of the `Simulator GUI`.
  * net.pnml.xmi --- An EMF representation of the PNML file that represents the Petri net corresponding to the model to be analysed.
  This file is automatically generated using the M2M transformation.
  * net.gspn.net --- A `GreatSPN-specific representation of the Petri net corresponding to the model to be analysed.
  This file is automatically generated using the M2T transformation.
  * net.gspn.def --- A `GreatSPN`-specific file corresponding to the model to be analysed.
  This file is automatically generated using the M2T transformation.
  * result.txt --- The result of the analysis.
  This file is automatically generated by `GreatSPN`.

![The workspace, showing the result of the simulation](https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0016.png)
