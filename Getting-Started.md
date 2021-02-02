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
Therefore, we need to open the  `Run Configurations...` window  either
by selecting the `Run as -> Run Configurations...` option from the contextual menu associated to the UML model (`Project Explorer` view)
or by clicking the `clock` button (red marked in the figure below).

<img src="https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0004.png" width="500">

#### Selecting the `Run as -> Run Configurations...` option
In this case we can create a new `DICE Simulation` configuration from scratch from the `Run Configuration...` windows:

<img src="https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0005.png" width="800">

#### Clicking the  the `clock` button option
In this case a `DICE Simulation` configuration is created (called `Model`) that is filled with the information
retrieved from the UML model profiled with MARTE:

<img src="https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0006.png" width="800">

Note that, depending on the annotations defined in the UML model, the `Model` configuration can be partially filled or complete. 
In the running example it is complete and a simulation experiment can be run without any changes.

The figure above shows the `Main` tab of the `Model`configuration where it is possible to select:
* The `Model to Analyse`, i.e., a UML model annotated with MARTE, by browsing in the worksapce
* The `Active scenario`, by selecting the possible `GaScenario` in the model (the running example includes one one)
* The `NFP to calculate`, i.e., the type of analysis: `Performance` or `Reliability`

Moreover, the tables shown at the bottom of the `Main` tab can be used to customize the values assigned to the input parameters 
specified in the UML model.

The `Filters` tab of the `Model` configuration is shown in the following figure:

<img src="https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0007.png" width="800">

It includes two panels:
* The `Measure` panel, where it is possible to select/deselect the metrics to be estimated during the simulation experiment: 
such metrics, like the input parameters, are retrieved from the UML model annotated with MARTE.
* The `Sensitivity analysis` panel, where it is possible to select/deselect the input parameter configurations.
Observe that the tool generates all the possible parameter configurations from the range of values assigned to the input parameters
in the `Main` tab.

The `Parameters` tab of the `Model` configuration is shown in the following figure:

<img src="https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0008.png" width="800">

It includes `General` and `Simulation parameters` of the [GreatSPN simulator](https://github.com/greatspn/SOURCES).
In particular, the following are relevant for controlling the duration of a simulation run:
* `Maximum simulation execution time`, a simulation run lasts at most the time value set to this parameter
* `Confidence level`, the level of the confidence intervals computed for the metrics of the performance model
* `Accuracy`, the accuracy of the estimated metrics of the performance model. It is expressed as percentage and it is an integer number
(lower the value, higher is the accuracy).  

This tab also shows the path of the GreatSPN simulator executable in the simulation server (`WNSIM File Path`).

Remember to save the changes in a tab of the `Model` configuration windows by clicking the `Apply` button before launching a simulation
experiment.

### Running a simulation experiment

A simulation experiment is run by clicking the `Run` button in the `Model`configuration window and it consists of as many simulation runs as the number of configurations selected in the  `Filters` tab.
In the running example, a simulation experiments consists of 10 simulation runs.

The simulation can be monitored using the `DICE Simulation` perspective that can be set by clicking the `clock` button (red marked in
the figure below):

<img src="https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0009.png">

The following figure, shows the `DICE Simulation` perspective while the simulation experiment is running.


<img src="https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0010.png">

In the figure, two key `views` can be identified: the `Debug` view and the `Console` view. The former shows information about the `Simulation process` (identifier, state, exit value, etc.); while the latter shows the messages that the simulation process dumps into the standard out and the standard error streams. In the case of `GreatSPN`, these messages allow to monitor the accuracy achieved by the running process and the number of simulation steps that have been already performed. If an error happens during the process of simulation, it will be notified in the `Console` view.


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
