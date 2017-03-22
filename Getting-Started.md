This section shows what the Simulation Tool looks like from the users' point of view, and provides a quick description on how to use it in combination with GreatSPN.
First, it is worth to recall that the modeling phase is done using Papyrus. Since there exists extensive documentation on how to use this tool to create profiled UML models, we will not provide details on the usage of this specific tool.
Next figure shows a general view of the Papyrus modeling perspective. On the left of the figure, the different explorers (`Project Explorer`, `Model Explorer` and `Outline`) are shown. The rest of the figure shows the `Model Editor` and the `Properties` view.

![General view of the `Papyrus` modeling perspective in Eclipse/DICE-IDE](https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0000.png)

The model itself is depicted in the canvas of the `Model Editor`. Profiles, stereotypes and tagged values are defined using the `Properties` view.
The following images show in the `Properties` view some tagged values (of the `GaStep` MARTE stereotype) that are applied to some model elements. Specifically, the first figure shows the `host demand` tagged value of the `M1` element (defined as `(value=0.5, unit=s, statQ=mean, source=assm)`), while the second one shows the `prob` tagged value of the control flow between `M2` and `R3` (`(value=$p1 ce=assm)`). `Tagged values` are specified in Papyrus-MARTE using the so-called `Value Specification Modeling` language. As it can be seen, a variable (`$p1`) has been used for the latter (we will explain more on variables later on this section). 

![`Host demand` tagged value of the `M1` element, prototyped as `GaStep` from `MARTE}](https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0002.png)


![`Prob` tagged value of the control flow between `M2` and `R3`, prototyped as `GaStep` from `MARTE`](https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0003.png)

A SSH connection to the simulation server must be provided before launching the simulation. The simulation server hosts the GreatSPN tool, which is in charge of computing the performance metrics selected by the user. The SSH connection is configured in Eclipse - Window - Simulation Tools - SSH connection. Next, we show the drop-down button that is used to open the `Launch Configurations...` window, in which the `Simulator GUI` has been integrated.

![Open the `Run Configurations\ldots} window](https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0005.png)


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
