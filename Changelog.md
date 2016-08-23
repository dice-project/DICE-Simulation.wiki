## v0.3.2 - Major alpha release
*Move baseTimeUnit ToolInfo creation to helper
Reorganize transformations
Refactor code and move some helpers into a library
Fix wrong abstract modifier
Register the SD transformation (currently with empty content)
Rename transformation files
Extract abstract parent class
Improve eval() error notification
Remove unused eval blacbox
Fix not closed simulations on early error
Fix orphan immediate ToolInfos
Fix dependencies and add for Papyrus SDK + MARTE   Merge: 423e730 278e8ea    Merge branch 'm2m-redesign'
Update metadata  - Add minimum versions for all dependencies - Fix some plugins' name and vendor - Recompute dependencies for plugins and features
Remove dependency from UI plugin
Improve log messages
Change perspective
Improve logging
Do not notify error when process is killed
Reorganize perspective
Add Simulation perspective
Include new libraries
Improve killing capabilites
Improve view  Add new icons Allow to open tool result only when available Add decoration to title and auto-visible features
Improve responsiveness in Debug UI
Use factory method
Refactorize launcher delegate
Make registry synchronized
Add return codes constants
Remove Units enumeration
Finish metrics calculators with unit handling
Update models  Remove Units datatype Add scenarioStereotypes to scenarios Small fixes in code to avoid a ConcurrentModificationException
Add units handling capabilities
Remove old pnconstants uri mapping
Reformat code
Fix NPE and improve intervals definition in launch GUI
Add BaseUnits and refactor
Change MeasureConverter to MeasureCalculator
Add percentage unit
Tweak some label providers
Create open result action and improve UI
Add functionality to compute the final results
Add icons and fix providers
Make result appear as child
Update to new definition of results
Delete Measures enum class
Change simulation results, add activator and reorganize packages
Update diagram
Remove Measures enum type, moving to an extension-based contribution
Improve extension point for supported metrics
Move supported measures declaration to simulator plugin
Make DomainMeasure a concrete class
Update diagram
Delete old MeasuresConverter interface
Remove supported metrics (moved to plugin providing the simulator)
Change MeasureConverter definition avoiding inheritance from EObject
Update diagrams
Update label provider
Change getText of CustomWnsimResultItemProvider
Add icons for WNSIM results
Customize labels for WNSIM results
Fix unique attribute
Save partial results when available
Add support for WNSIM results
Add link to sources
Fix WNSIM model and add confidence interval info
Add timeout support
Avoid overwriting configurations with the same name
Fix m2t transformation for transitions without incoming or outgoing arcs
Add rule info in traceability links
Fix broken links in traceability models
Fix bug (using name instead of literal for WNSIM opts) & disable tracing
Fix bug (missing space in WNSIM command)
Fix typo in UI message
Update ad2pnml transformation with resources and traceability
Update target platform
Update SSHj to v0.16.0
Switch to v0.2.0 to fix compatibility with Neon and Papyrus 2.0
Update activity-diagram example
Convert tool info mappings into helpers to force generation of objects
Regenerate Acceleo files
Add lost acceleo file
Delete old transformations
Update manifest
Update M2T files
Revert changes in import statement
Fix NPE emerged from the migration
Add Eclipse Graphviz to target platform
Update blackboxes and uri mappings to Neon
Delete outdated examples
Update M2M transformations to match new models and improve error handling
Update transformations and utils to match new tool infos
Update invocation code to new simulation models
Update invocation UI to new models and add registry view
Update simulation models
Add new icons
Update simulator to match interfaces from simulation.models
Remove outdated classes and interfaces
Remove dangling icons and images
Remove unused old SSHj jar libs
Remove unused blackbox
Remove old jar libraries
Update target platform to Neon
Remove unused ToolInfoUtils
Update to Java 1.8 for Neon
Update to Java 8 for Neon and upgrade SSHj to 0.16
Move to SSHj 0.16
Interim version of the new invocator
Interim version of the QVT transformations
Update models and add extension points declarations for transformations, metrics and scenarios
Add adapter to listen working dir changes and renaming
Refactor management of ILaunchConfigurations to SimulationDefinitionConfigurationHandler
Remove the no longer necessary pnconfig project
Add default simulator logic
Reorganize dependencies
First version of the new launch UI
Update simulation models
Remove included jars
Remove unused class
Remove dependency from Apache lang
Remove reexported ivy dependencies
Add Apache collections to exported libraries
Disable invocation logic
New invocation window, partial implementation
Update models project
New mockups UIs for the simulation GUI
Export new utils package
Add Highlighter class, that draws a hover arrov between controls
Add UiConstants class
Refactor scenarios management
Configure save action
Add conversion delegates and derived features implementation
Delete unused genmodels to avoid inconsistencies
Regenerate java code
Refactor simulation models
Fix initial marking
First attempt to handle deployment information in activity diagrams
First attempt to support deployment in activity diagrams
Add support for extDelay in InitialNodes
Rename "close" transition
Fix search variables in UML annotations
Set the locationURI of the menu to "menu:org.dice.menu.tools". Completes and fixes #2

## v0.1.6 - Minor alpha release
Set the category of the root preferences page to "org.dice.ui.preferences". Fixes #2
Add new simulation core models
Update README.MD
Create simulation models plug-in
Add profile usage documentation
Add SD transformation and refactor existing transformations
Add SD example
Update AD example
Update project preferences
Add blackboxes for globalIds and error handling
Change contextual operations
Add metamodels for sequence diagrams
Add metamodel for Sequence Diagrams
Set Simulation toolbar label
Reorganize ad figures
Add uml/ad.png file

## v0.1.5 - Minor alpha release
Removed unused dependency

## v0.1.4 - Minor alpha release
Change dependencies 
Add dependency from fr.lip6.pnml.framework.pthlpng

## v0.1.3 - Minor alpha release
Fix commands visibility
Remove qualifier from SSHj library

## v0.1.2 - Minor alpha release
Add integration with Papyrus basic UIs, fixes #1
Add quick start feature
Add quickstart feature   
Update README.MD
Restore welcome view if maximized when the wizard is launched
Fix new example project wizard
Update features
Refactor SSHJ to another feature

## v0.1.1 - Minor alpha release

Externalize Strings
Externalize strings
Attach sources to library
Fix typo
Rename GreatSPN-Through-SSH Simulator
Fix Acceleo build options
Add examples to binary build
Update feature dependencies
Remove wrong dependency
Add feature metadata
Add features   Merge: e542521 2273db4    Merge branch 'master' of https://github.com/dice-project/DICE-Simulation.git
Fix vendor
Update README.md  
Add url of update site
Add generateGspn.xml to .gitignore
Add plugins description
Add SSH UI provider Refactor common functionality in core plugin
Fix runtime preferences
Add conection properties page
Change IKeyAuthProvider signature
Fix extension point definition
Ignore bin
Rename target platform
Update target platform
Update target platform
Create target platform definition
Add bin to .gitignore
Save result file to workspace too
Improve exit status notification to consider channel failures
Remove logging from stream redirector
Quick and dirty mod to save raw results as a process property
Implement getRawResults
Add README.MD
Remove unused var
Remove empty profile applications from example
* Refactor constants
* Refactor the local connection provider
* Add better simulation ID handling

## v0.1.1 - First alpha release