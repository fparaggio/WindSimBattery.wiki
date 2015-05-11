During my internship at [WindSim](http://www.windsim.com) in order to define a [VV&UQ strategy as defined by the Wakebench Task 31](https://github.com/fparaggio/WindSimBattery/wiki/Development-of-an-automatic-grid-for-the-CFD-model-WindSim), it has been necessary to perform several sensitivity analysis for each test case. This required the implementation of software tools that would make easier the launch and the post-processing of a large number of simulations automatically. 

Despite I repute that the most proper language to deal with wind data is Python ([see here some parsers I developed during the internship](https://github.com/fparaggio/Python-WindSim)) all the software has been written in C#. This allowed a better integration with the WindSim team and development plan.

Most of the developed code has been released under the [GNU AFFERO GENERAL PUBLIC LICENSE  Version 3](http://www.gnu.org/licenses/agpl-3.0-standalone.html)
![AGPLV3](http://www.gnu.org/graphics/agplv3-155x51.png)

The code has been developed following the [Test Driven Development methodology](http://en.wikipedia.org/wiki/Test-driven_development).

A brief description of all developed components follows. Feel free to contact me at fparaggio (at) gmail.com for any further info and consulting.

**Please note** that the [git repository](https://github.com/fparaggio/WindSimBattery) contain three different branches that should be merged. This allowed a very fast delivery of the thesis project on a single user perspective.  Please contact the author for further infos.

### 2.1.1 WindSimBattery
The tool named WindsimBattery developed by the author of this report, works in this way:
* The user creates a "reference project" using the software WindSim, initializing the main parameters and maps
* The user initializes the number of simulations to be performed, the specific parameters of each simulation, the domain extension, the characteristics of the grid for each simulation in an excel sheet. Further the coordinates where it is interested in getting the vertical profiles of the simulated variables are needed.
* The test battery creates a new project for each simulation defined in the excel file, generate the files for the grid (.bws), save the parameters into this new project file and start the simulation. 
* The simulation is interrupted every certain number of sweeps to check the convergence and cycle parameters are recorded in a specific excel file. Convergence criteria can be setted on all the WindField parameters.
* Once the simulation has reached the convergence criteria the required profiles are extracted and written to an excel output file. 

All the results are easily accessible in an Excel spreadsheet and comparable with all the parameters of their simulations. A diagram that describes the test battery operation is below.

![Francesco Paraggio Test Battery](https://farm9.staticflickr.com/8854/17331087968_e8a1ac712c.jpg)

### 2.1.2 Parsers and data extrapolation
To allow more automation both in the post processing and during the simulation for convergence checking the following code has been developed:
* Project file parser and writer allowing to read project parameters, WindField, layout etc, change it and save it.
* Data parsers and interpolators taking data directly from the Phoenix source files (.phi and .xyz files) and writing data in a C# WindField model in which each cell parameters and shape is easily accessible.
* WindField model allowing extraction of each simulation parameter profile, interpolated or center of the cell value at any domain 3d coordinate. Extraction of the closest cells and their distance for any domain 3d coordinate.
* A .gws file (containing elevation data and roughness) parser and spatial interpolation tools have been developed to allow testing of custom grids.

### 2.1.3 Convergence criteria tools
Simulation convergence has been verified by two new criteria implemented. The tool run the simulation and stops it each cycle (defined by a custom sweeps number), check the criteria, recorded and simulation restarted. Criteria can be easily written using all the WindField parameters. Cycle convergence parameters are recorded in a specific project simulation excel file in the project folder allowing users checking its effectiveness and behaviour.

### 2.1.4 BWS Builders
Due the limited option given by the standard software three different blocking file generators have been developed: Geometrical, Aritmetical and Automatic.  The first and the second build grids with geometrical and arithmetical series distribution along the vertical axis both departing from two of these parameters: the height of first cell, expansion factor , number of layers and total height. The third generator build a blocking file optimizing the height of the first cell starting from the roughness map as described in the Monin-Obukhov testcase.

### 2.1.5 Terrain complexity tool
To allow a better understanding of the results an IEC 61400-1 site complexity tool has been developed. The library allow to calculate “ic” value starting from the the .gws file, turbine position and dimensions and the windrose at the turbine position. Algorithm flowchart follows.

![Francesco Paraggio Test Battery](https://farm9.staticflickr.com/8838/17333279949_3b945dbc99_c.jpg)