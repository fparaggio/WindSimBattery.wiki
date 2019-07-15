Master Thesis project developed during a 5 month internship at [WindSim](http://www.windsim.com) 

### 1.1 OBJECTIVES
Internship objectives were provide to [IEA Task 31 - Wakebench](https://community.ieawind.org/task31/home) the best result possible and highlight a wind and wakes simulation quality-checked procedure.  The project was organized in test cases benchmark exercises. The author has been asked to design an evaluation strategy that shows that the model is formulated properly and provides an accurate representation of the real world from the point of view of the intended uses of the model.

This project required the implementation of software tools that would make easier the launch and the post-processing of a large number of simulations automatically. A general description of the code is available [here](https://github.com/fparaggio/WindSimBattery/wiki/WindSimBattery) 

### 1.2 TESTCASE RESULT
#### 1.2.1 Monin-Obukhov
This mandatory test case intends to demonstrate the model ability to reproduce the analytical expressions of the predicted profiles in several cases of neutral or stratified atmosphere. The analytical expressions come from the Monin-Obukhov theory.
![Monin Obukhov Wakebench Testcase Domain](https://farm9.staticflickr.com/8832/17516694982_d421ef88c6.jpg)

_Case domain (above) and parameters (below)_

![Monin Obukhov Wakebench Testcase Parameters](https://farm8.staticflickr.com/7775/16896331524_6625e4278c.jpg)

Two different types of calculation domain's vertical discretization were evaluated using the arithmetic and geometric progressions. A grid sensitivity study has been carried out for both the above discretization. 

The simulations have been built coupling the two discretization at the same horizontal resolution and number of layers. In this way it has been possible compare the two discretization results at the same calculation cost (number of total cells). The goodness of the results has been assessed using the simulated roughness (zstim). This value is obtained from the equation that best approximates the theoretical results of the simulations at the outlet of the domain (point P in the case domain figure).  The simulation convergence has been assessed according to a test case specifically developed criteria, checking the stabilization of the expected results.

![Francesco Paraggio Thesis - Convergence example](https://farm6.staticflickr.com/5467/16898578813_4ddff57282.jpg)

_Convergence specific case criteria developed by the author - Different horizontal and vertical resolution - roughness 0.0002 neutral case - Geometrical discretization_

The grid independence has been evaluated using a very popular method in computational fluid dynamics called Grid Convergence Index (GCI) developed by Roache [P. J. Roache (1997), Quantification of uncertainty in computational fluid dynamics, Annual Review of Fluid Mechanics Vol. 29: 123-160].

![Francesco Paraggio Thesis - Grid independence check example 2](https://farm8.staticflickr.com/7798/17516691992_ed8d94c045.jpg)

_Grid independence check for different first cell above the ground height cases - roughness 0.0002 neutral case - Geometrical discretization_

The parametric analysis highlighted three important aspects:

* The horizontal resolution ratio impact on the results quality an order of magnitude lower than the vertical resolution.
* Results quality strongly depends on the height of the first cell above the ground.
* Best results are carried using an height of the first cell almost 6 times the roughness height.
* The results dependence on the height of the first cell of the grid above the ground highlight a strong dependence on the wall functions.

![Francesco Paraggio Thesis - UCRT example](https://farm8.staticflickr.com/7765/17331302500_5a01ef829e.jpg)

_Ucrt (above) and TKE (below) profiles for different first cell above the ground height - roughness 0.0002 neutral case_ 

![Francesco Paraggio Thesis - TKE example](https://farm9.staticflickr.com/8721/17492503786_e10e99495d.jpg)

The results have been extended on broader range of roughnesses and the height of first cell trend that optimizes the results has been extrapolated.

![Francesco Paraggio Thesis - First cell height extrapolation](https://farm8.staticflickr.com/7691/17492503586_57b6ba29f2.jpg)

_Height of first cell giving the best result for different roughnesses_

An automatic grid procedure has been developed as experimental application of the above results. The developed software generate a grid that optimizes the application of the height of first cell above in a roughness variable domain.

![Francesco Paraggio Thesis - Automatic Gridding Concept extrapolation](https://farm8.staticflickr.com/7684/17516688042_9b4c96f2e9.jpg)

_Automatic grid concept for varying first cell height at different roughnesses (two different green tones)_

A new WindField model has been developed in order to extract for each cell the shape parameters allowing more control of the generated grid. A smoothing algorithm for the first cell height maps has been developed in the case of the roughness changes would generate extremely deformed cells such as to affect the convergence of the simulation.

#### 1.2.2 Askervein Hill 
The famous test case has been addressed by using the automatic grid according to the methodology described in the previous chapter. Height of the domain and the height of the boundary layer have been set to 500 meters above the highest terrain point, and an grid independence study has been performed for a domain of about 6 X 6 km ensuring a buffer of 2 km around all the measuring points.

![Francesco Paraggio Thesis - Automatic Gridding Concept extrapolation](https://farm9.staticflickr.com/8886/17492502076_d1a800ec69.jpg)

_Askervein Hill map and anemometer positions_

The convergence of the simulations has been evaluated according to a test case specifically developed criteria, which evaluate the speedup stabilization on all anemometers of the run.

![Francesco Paraggio Thesis - Askervein Hill results](https://farm9.staticflickr.com/8707/16898570403_137f3faab1.jpg)

Askervein Hill test case first results - Anemometers line AA
The automatic grid appears to offer promising results such as to encourage further analysis. For its commercial application a more extensive validation and verification of stability of the results need to be verified. Unfortunately it was not possible to compare the results with the standard WindSim automatic grid.