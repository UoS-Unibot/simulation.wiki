# EvoRS#
## Quick start#
To start with, see org.evors.examples.KJunior_Simulation.java. This is fully commented and shows how to use the simulation API. The source is fairly well covered by javadoc (still working on generating HTML javadoc)
##Overview#
This project contains a lot of classes; where possible functionality is separated into different groups so stuff can be used completely independently of each other. For example the UI and visualisation are handy tools but not strictly necessary, and can be completely ignored. Similarly my own GA implemented is provided in the genesis package; elements of this (e.g. the genotype functions) could be reused for other GA implementations. I also have a CTRNN implementation that can be used with any GA that can provide a floating point array of gene values.

##Package guide#
![Package guide](http://i.imgur.com/9RW0q15.png)
###Core#
Contains the base classes necessary for running the simulation. The central architecture of the library is described by the relationships between RunController, IRobotBody and IRobotController. See the javadoc for these interfaces for more information.
####core.io#
Contains a couple of useful utility classes for logging data and saving it to a CSV file.
####core.util.geometry#
The heart of the simulation; contains classes representing various shapes with geometry calculations.
###Genesis#
Contains the GA implementation. A GA optimises parameters specified in a 