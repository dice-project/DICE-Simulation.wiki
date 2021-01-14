Once the installation has finished, you'll be allowed to directly launch the DICE Simulation Tool by clicking *Launch*:

![Installation finished](img/launch-after-install.png)

Then, first you'll be presented the Eclipse splash window, and then, you'll be allowed to set the location of your workspace (i.e., where all your working files will be stored):

![Eclipse splash](img/splash.png)

![Select workspace](img/set-workspace.png)

Once you set the workspace and click on *Launch*, the splash screen will show a progress bar, and finally, the welcome screen will be shown with to shortcuts to start with the DICE Simulation Tool: ***Configure GreatSPN SSH Connection*** and ***DICE Simulation Examples***.

![Initial setup](img/initial-setup.gif)

### Configure GreatSPN SSH Connection

As aforementioned in initial section of this wiki, the DICE Simulation Tool uses GreatSPN as its simulation backend, which must be installed in a Linux computer which can be accessed via SSH.
The ***Configure GreatSPN SSH Connection*** shortcut will show us a preferences page where we will be able to introduce the SSH connection data.

Assuming that GreatSPN is available in a docker container as explained in the  [Prerequisites](Prerequisites) section, we will only have to specify the *Host* (i.e. `localhost`), the *Port* (`2222`), the *User name* (`user`), and the *Password* (`password`).
If you are using a different host, or a different authentication method (for example, a SSH key) you only need to specify the connection data accordingly.

### DICE Simulation Examples

Once the connection data has been set up, you can directly create an example project with an example model using the ***DICE Simulation Examples*** shortcut.
That will create a new project in the workspace with the needed files in it.

To learn more on the provided examples, see the [*Getting Started: An illustrative example*](Getting-Started) section.



