# Coherent Noise
## Simplex
Smooth gradient noise from an N dimensional simplex grid
Developed by Ken Perlin in 2001

[[images/Simplex.png]]
### Feature Scale `= 100.0f`
Effectively `1.0 / frequency`
### Output Min `= -1.0f`
Minimum bound of output range
### Output Max `= 1.0f`
Maximum bound of output range
### Type `= Standard`
Noise character style
* Standard (Default)
* Smooth
## Perlin
Smooth gradient noise from N dimensional grid
Developed by Ken Perlin in 1983

[[images/Perlin.png]]
### Feature Scale `= 100.0f`
Effectively `1.0 / frequency`
### Output Min `= -1.0f`
Minimum bound of output range
### Output Max `= 1.0f`
Maximum bound of output range
## Value
Smooth gradient noise from N dimensional grid

[[images/Value.png]]
### Feature Scale `= 100.0f`
Effectively `1.0 / frequency`
### Output Min `= -1.0f`
Minimum bound of output range
### Output Max `= 1.0f`
Maximum bound of output range
## Cellular Value
Returns value of Nth closest cell
Value is generated using white noise

[[images/Cellular Value.png]]
### Minkowski P - Hybrid Lookup '= 1.5f`
Only affects Minkowski distance function
1 = Manhattan
2 = Euclidean
### Jitter Modifier - Hybrid Lookup '= 1.0f`
Above 1.0 will cause grid artifacts
0.0 will output a uniform grid
### Feature Scale `= 100.0f`
Effectively `1.0 / frequency`
### Output Min `= -1.0f`
Minimum bound of output range
### Output Max `= 1.0f`
Maximum bound of output range
### Distance Function `= Euclidean Squared`
How distance to closest cells is calculated
Hybrid is EuclideanSquared + Manhattan
* Euclidean
* Euclidean Squared (Default)
* Manhattan
* Hybrid
* Max Axis
* Minkowski
### Value Index `= 0`
Nth closest cell
## Cellular Distance
Returns distance of Nth closest cell
Distance of Index0 and Index1 are combined according to return type
Returned value is always positive except when using Index0Sub1 and Index0 > Index1

[[images/Cellular Distance.png]]
### Minkowski P - Hybrid Lookup '= 1.5f`
Only affects Minkowski distance function
1 = Manhattan
2 = Euclidean
### Jitter Modifier - Hybrid Lookup '= 1.0f`
Above 1.0 will cause grid artifacts
0.0 will output a uniform grid
### Feature Scale `= 100.0f`
Effectively `1.0 / frequency`
### Output Min `= -1.0f`
Minimum bound of output range
### Output Max `= 1.0f`
Maximum bound of output range
### Distance Function `= Euclidean Squared`
How distance to closest cells is calculated
Hybrid is EuclideanSquared + Manhattan
* Euclidean
* Euclidean Squared (Default)
* Manhattan
* Hybrid
* Max Axis
* Minkowski
### Distance Index 0 `= 0`
Nth closest cell
### Distance Index 1 `= 1`
Nth closest cell
### Return Type `= Index0`
How to combine Index 0 & Index 1
* Index0 (Default)
* Index0Add1
* Index0Sub1
* Index0Mul1
* Index0Div1
## Cellular Lookup
Returns value of closest cell
Value is generated at the cell center using the lookup source

### Lookup - Node Lookup
Used to generate cell values
### Minkowski P - Hybrid Lookup '= 1.5f`
Only affects Minkowski distance function
1 = Manhattan
2 = Euclidean
### Jitter Modifier - Hybrid Lookup '= 1.0f`
Above 1.0 will cause grid artifacts
0.0 will output a uniform grid
### Feature Scale `= 100.0f`
Effectively `1.0 / frequency`
### Distance Function `= Euclidean Squared`
How distance to closest cells is calculated
Hybrid is EuclideanSquared + Manhattan
* Euclidean
* Euclidean Squared (Default)
* Manhattan
* Hybrid
* Max Axis
* Minkowski
