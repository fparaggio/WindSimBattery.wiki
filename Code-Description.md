# 2.1 DEVELOPED CODE
In order to define a VV&UQ strategy as defined by the Wakebench Task 31, it has been necessary to perform several sensitivity analysis for each test case. This required the implementation of software tools that would make easier the launch and the post-processing of a large number of simulations automatically. 
All the software was written in C# by following the Test Driven Development methodology. Test coverage reached is almost 80% of the code. A brief description of all developed components follows and a more detailed description is available upon request.

## 2.1.1 Test Battery
The tool named Test Battery developed by the author of this report, works in this way:
The user creates a "reference project" using the software WindSim, initializing the main parameters and maps

The user initializes the number of simulations to be performed, the specific parameters of each simulation, the domain extension, the characteristics of the grid for each simulation in an excel sheet. Further the coordinates where it is interested in getting the vertical profiles of the simulated variables are needed.

The test battery creates a new project for each simulation defined in the excel file, generate the files for the grid (.bws), save the parameters into this new project file and start the simulation. 

The simulation is interrupted every certain number of sweeps to check the convergence and cycle parameters are recorded in a specific excel file. Convergence criteria can be setted on all the WindField parameters.

Once the simulation has reached the convergence criteria the required profiles are extracted and written to an excel output file. 

All the results are easily accessible in an Excel spreadsheet and comparable with all the parameters of their simulations. A diagram that describes the test battery operation is below.

![Francesco Paraggio Test Battery](https://farm9.staticflickr.com/8854/17331087968_e8a1ac712c.jpg)

