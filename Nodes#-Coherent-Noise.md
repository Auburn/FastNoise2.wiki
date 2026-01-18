# Coherent Noise
## Simplex
Smooth gradient noise from an N dimensional simplex grid<br/>
Developed by Ken Perlin in 2001

[[images/Simplex.png]]
### Feature Scale `= 100.0f`
Effectively `1.0 / frequency`
### Seed Offset `= 0`
This value is added to the seed before generation<br/>
Doesn't affect the seed passed to child nodes<br/>
Useful if you have multiple nodes of the same type and want them to give different outputs
### Output Min `= -1.0f`
Minimum bound of output range
### Output Max `= 1.0f`
Maximum bound of output range
## Super Simplex
Extra smooth gradient noise from an N dimensional simplex grid<br/>
Slower to generate than Simplex noise<br/>
Developed by K.jpg

[[images/Super Simplex.png]]
### Feature Scale `= 100.0f`
Effectively `1.0 / frequency`
### Seed Offset `= 0`
This value is added to the seed before generation<br/>
Doesn't affect the seed passed to child nodes<br/>
Useful if you have multiple nodes of the same type and want them to give different outputs
### Output Min `= -1.0f`
Minimum bound of output range
### Output Max `= 1.0f`
Maximum bound of output range
## Perlin
Smooth gradient noise from N dimensional grid<br/>
Developed by Ken Perlin in 1983

[[images/Perlin.png]]
### Feature Scale `= 100.0f`
Effectively `1.0 / frequency`
### Seed Offset `= 0`
This value is added to the seed before generation<br/>
Doesn't affect the seed passed to child nodes<br/>
Useful if you have multiple nodes of the same type and want them to give different outputs
### Output Min `= -1.0f`
Minimum bound of output range
### Output Max `= 1.0f`
Maximum bound of output range
## Value
Smooth gradient noise from N dimensional grid

[[images/Value.png]]
### Feature Scale `= 100.0f`
Effectively `1.0 / frequency`
### Seed Offset `= 0`
This value is added to the seed before generation<br/>
Doesn't affect the seed passed to child nodes<br/>
Useful if you have multiple nodes of the same type and want them to give different outputs
### Output Min `= -1.0f`
Minimum bound of output range
### Output Max `= 1.0f`
Maximum bound of output range
## Cellular Value
Returns value of Nth closest cell<br/>
Value is generated using white noise

[[images/Cellular Value.png]]
### Minkowski P `= 1.5f` _- Hybrid Lookup_
Only affects Minkowski distance function<br/>
1 = Manhattan<br/>
2 = Euclidean
### Grid Jitter `= 1.0f` _- Hybrid Lookup_
How much to displace cells from their uniform grid position<br/>
0.0 will output a uniform grid<br/>
Above 1.0 will cause grid artifacts
### Size Jitter `= 0.0f` _- Hybrid Lookup_
Apply a random multiplier each cell's distance calculation<br/>
Causes more variation in cell size<br/>
Can cause grid artifacts
### Feature Scale `= 100.0f`
Effectively `1.0 / frequency`
### Seed Offset `= 0`
This value is added to the seed before generation<br/>
Doesn't affect the seed passed to child nodes<br/>
Useful if you have multiple nodes of the same type and want them to give different outputs
### Output Min `= -1.0f`
Minimum bound of output range
### Output Max `= 1.0f`
Maximum bound of output range
### Distance Function `= Euclidean Squared` _- Enum_
How distance to closest cells is calculated<br/>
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
Returns distance of Nth closest cell<br/>
Distance of Index0 and Index1 are combined according to return type<br/>
Returned value is always positive except when using Index0Sub1 and Index0 > Index1

[[images/Cellular Distance.png]]
### Minkowski P `= 1.5f` _- Hybrid Lookup_
Only affects Minkowski distance function<br/>
1 = Manhattan<br/>
2 = Euclidean
### Grid Jitter `= 1.0f` _- Hybrid Lookup_
How much to displace cells from their uniform grid position<br/>
0.0 will output a uniform grid<br/>
Above 1.0 will cause grid artifacts
### Size Jitter `= 0.0f` _- Hybrid Lookup_
Apply a random multiplier each cell's distance calculation<br/>
Causes more variation in cell size<br/>
Can cause grid artifacts
### Feature Scale `= 100.0f`
Effectively `1.0 / frequency`
### Seed Offset `= 0`
This value is added to the seed before generation<br/>
Doesn't affect the seed passed to child nodes<br/>
Useful if you have multiple nodes of the same type and want them to give different outputs
### Output Min `= -1.0f`
Minimum bound of output range
### Output Max `= 1.0f`
Maximum bound of output range
### Distance Function `= Euclidean Squared` _- Enum_
How distance to closest cells is calculated<br/>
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
### Return Type `= Index0` _- Enum_
How to combine Index 0 & Index 1
* Index0 (Default)
* Index0Add1
* Index0Sub1
* Index0Mul1
* Index0Div1
## Cellular Lookup
Returns value of closest cell<br/>
Value is generated at the cell center using the lookup source

### Lookup _- Node Lookup_
Used to generate cell values
### Minkowski P `= 1.5f` _- Hybrid Lookup_
Only affects Minkowski distance function<br/>
1 = Manhattan<br/>
2 = Euclidean
### Grid Jitter `= 1.0f` _- Hybrid Lookup_
How much to displace cells from their uniform grid position<br/>
0.0 will output a uniform grid<br/>
Above 1.0 will cause grid artifacts
### Size Jitter `= 0.0f` _- Hybrid Lookup_
Apply a random multiplier each cell's distance calculation<br/>
Causes more variation in cell size<br/>
Can cause grid artifacts
### Feature Scale `= 100.0f`
Effectively `1.0 / frequency`
### Seed Offset `= 0`
This value is added to the seed before generation<br/>
Doesn't affect the seed passed to child nodes<br/>
Useful if you have multiple nodes of the same type and want them to give different outputs
### Distance Function `= Euclidean Squared` _- Enum_
How distance to closest cells is calculated<br/>
Hybrid is EuclideanSquared + Manhattan
* Euclidean
* Euclidean Squared (Default)
* Manhattan
* Hybrid
* Max Axis
* Minkowski
