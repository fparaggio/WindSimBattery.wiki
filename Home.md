# Development of an automatic grid for the CFD model WindSim 
## 1.1 OBJECTIVES
Internship objectives were provide to **IEA Task 31 - Wakebench** the best result possible and highlight a wind and wakes simulation quality-checked procedure.  The project was organized in test cases benchmark exercises. The author has been asked to design an evaluation strategy that shows that the model is formulated properly and provides an accurate representation of the real world from the point of view of the intended uses of the model.
## 1.2 TESTCASE RESULT
### 1.2.1 Monin-Obukhov
This mandatory test case intends to demonstrate the model ability to reproduce the analytical expressions of the predicted profiles in several cases of neutral or stratified atmosphere. The analytical expressions come from the Monin-Obukhov theory.
![Monin Obukhov Wakebench Testcase Domain](https://farm9.staticflickr.com/8832/17516694982_d421ef88c6.jpg)

_Case domain (above) and parameters (below)_

![Monin Obukhov Wakebench Testcase Parameters](https://farm8.staticflickr.com/7775/16896331524_6625e4278c.jpg)

Two different types of calculation domain's vertical discretization were evaluated using the arithmetic and geometric progressions. A grid sensitivity study has been carried out for both the above discretization. 

The simulations have been built coupling the two discretization at the same horizontal resolution and number of layers. In this way it has been possible compare the two discretization results at the same calculation cost (number of total cells). The goodness of the results has been assessed using the simulated roughness (zstim). This value is obtained from the equation that best approximates the theoretical results of the simulations at the outlet of the domain (point P in the case domain figure).  The simulation convergence has been assessed according to a test case specifically developed criteria, checking the stabilization of the expected results.

![Francesco Paraggio Thesis - Convergence example](https://farm6.staticflickr.com/5467/16898578813_4ddff57282.jpg)

_Convergence specific case criteria developed by the author - Different horizontal and vertical resolution - roughness 0.0002 neutral case - Geometrical discretization_

The grid independence has been accepted with a maximum uncertainty of 7%. The grid independence uncertainty has been estimated using a very popular method in computational fluid dynamics called Grid Convergence Index (GCI) developed by Roache (1).

![Francesco Paraggio Thesis - Grid independence check example 2](https://farm8.staticflickr.com/7798/17516691992_ed8d94c045.jpg)

_Grid independence check for different first cell above the ground height cases - roughness 0.0002 neutral case - Geometrical discretization_

The parametric analysis highlighted three important aspects:

* The horizontal resolution ratio impact on the results quality an order of magnitude lower than the vertical resolution.
* Results quality strongly depends on the height of the first cell above the ground.
* Best results are carried using an height of the first cell almost 6 times the roughness height.
* The results dependence on the height of the first cell of the grid above the ground highlight a strong dependence on the wall functions.

