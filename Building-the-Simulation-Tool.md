## Building 

> ⚠️ **We strongly recommend you to check the [minimum required versions of Java](Compatibility-between-Eclipse-versions-and-the-DICE-Simulation-Tools) for the Eclipse/DICE Simulation tool version you plan to build. Maven should be run in a JVM meeting these requirements.** ⚠️ 
>
> Please, also notice that newer versions of Java have a shorter life cycle and as a consequence they may be deprecated by Tycho (the Eclipse build system). For that reason, we **strongly recommend you to only use [LTS versions of Java](https://www.oracle.com/java/technologies/java-se-support-roadmap.html) that meet the compatibility requirements**.

The DICE Simulation Tool is built with [maven](https://maven.apache.org/) and [Tycho](http://www.eclipse.org/tycho/). You only need a working installation of maven to build the DICE Simulation Tool by your own.

To build the plugins and create an update site, simply clone this repository, and execute the `clean` and `verify` maven phases in the root of the project. I.e.:

```
git clone https://github.com/dice-project/DICE-Simulation.git
cd DICE-Simulation
mvn clean verify
```

Once the compilation has finished, a readily usable update site will be generated in the `releng/update/target/repository` subdirectory.

## Tests

The build process also includes tests. Some of them, however, require a running GreatSPN instance. **Tests requiring GreatSPN are disabled by default.**

As in the case of running the DICE Simulation Tool, [you can use our Docker image to run the tests requiring GreatSPN](Prerequisites#greatspn).
In such a case, first launch the GreatSPN instance, and then explicitly ask for the execution of the integration tests by running:

```
mvn clean verify -Pintegration-tests
```

**If you changed any of the default configurations of our GreatSPN image, YOU MUST UPDATE the connection data used for the tests by editing the file [tests/es.unizar.disco.simulation.tests/src/test/resources/config.properties](tests/es.unizar.disco.simulation.tests/src/test/resources/config.properties).**

## Preparing a new release

In order to prepare a new release, it is necessary to change the version of all plugins, features, and pom.xml files at a time. To do this, simply execute (where x.x.x must be replaced by the desired version number):

```
mvn clean tycho-versions:set-version -DnewVersion=x.x.x-SNAPSHOT
```
