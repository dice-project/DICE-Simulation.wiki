Once the installation has finished, you'll be allowed to directly launch the DICE Simulation Tool by clicking *Launch*:

![Installation finished](img/launch-after-install.png)

Then, first you'll be presented the Eclipse splash window, and then, you'll be allowed to set the location of your workspace (i.e., where all your working files will be stored):

![Eclipse splash](img/splash.png)

![Select workspace](img/set-workspace.png)

Once you set the workspace and click on *Launch*, the splash screen will show a progress bar, and finally, the welcome screen will be shown with two shortcuts to start working with the DICE Simulation Tool: ***Configure GreatSPN SSH Connection*** and ***DICE Simulation Examples***.

![Initial setup](img/initial-setup.gif)

### Configure GreatSPN SSH Connection

As aforementioned in initial sections of this wiki, the DICE Simulation Tool uses GreatSPN as its simulation backend.
GreatSPN must be installed in a Linux computer accessible via SSH.
The ***Configure GreatSPN SSH Connection*** shortcut will show us a preference page where we will be able to introduce the SSH connection data.

Assuming that GreatSPN is available in a docker container as explained in the  [Prerequisites](Prerequisites) section, we will only have to specify the *Host* (i.e. `localhost`), the *Port* (`2222`), the *User name* (`user`), and the *Password* (`password`).
Assuming that GreatSPN is available in a docker container as explained in the  [Prerequisites](Prerequisites) section, we will only have to specify the *Host* (i.e. `localhost`), the *Port* (`2222`), the *User name* (`user`), and the *Password* (`password`).

The following screenshot shows:
* The `Preferences` view (left side) that can be launched by selecting Eclipse->Preferences... from the Eclipse menu:  
the user needs to choose the `SSH Connection` option to set the aforementioned parameters. Once the parameters have been set, to save
the changes push the `Apply` (or the `Apply and Close`) button;
* A white terminal in the host machine (top right side) that is used to run the docker image;
* A blue terminal in the host machine (bottom right side) that is used to check whether the SSH connection properly works.

![SSHConnection](https://github.com/dice-project/DICE-Simulation/raw/master/doc/images/screenshots/0020.png)

If you are using a different host, or a different authentication method (for example, a SSH key) you only need to specify the connection data accordingly through the `Preferences` view.

### DICE Simulation Examples

Once the connection data has been set up, you can directly create an example project with an example model using the ***DICE Simulation Examples*** shortcut.
That will create a new project in the workspace with the "PosidoniaSimplified" model.

To learn more on the provided example, see the [*Getting Started: An illustrative example*](Getting-Started) section.



