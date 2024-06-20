# Coherent Noise
## Simplex
[[images/Simplex.png]]
### Feature Scale - Float Variable
Default: 100
Effectively `1.0 / frequency`
### Output Min - Float Variable
Default: -1
Minimum bound of output range
### Output Max - Float Variable
Default: 1
Maximum bound of output range
## Open Simplex 2
[[images/Open Simplex 2.png]]
### Feature Scale - Float Variable
Default: 100
Effectively `1.0 / frequency`
### Output Min - Float Variable
Default: -1
Minimum bound of output range
### Output Max - Float Variable
Default: 1
Maximum bound of output range
## Perlin
[[images/Perlin.png]]
### Feature Scale - Float Variable
Default: 100
Effectively `1.0 / frequency`
### Output Min - Float Variable
Default: -1
Minimum bound of output range
### Output Max - Float Variable
Default: 1
Maximum bound of output range
## Value
[[images/Value.png]]
### Feature Scale - Float Variable
Default: 100
Effectively `1.0 / frequency`
### Output Min - Float Variable
Default: -1
Minimum bound of output range
### Output Max - Float Variable
Default: 1
Maximum bound of output range
## Cellular Value
[[images/Cellular Value.png]]
### Minkowski P - Hybrid Lookup
Default: 1.5
Only affects Minkowski distance function
1 = Manhattan
2 = Euclidean
### Jitter Modifier - Hybrid Lookup
Default: 1
Above 1.0 will cause grid artifacts
### Feature Scale - Float Variable
Default: 100
Effectively `1.0 / frequency`
### Output Min - Float Variable
Default: -1
Minimum bound of output range
### Output Max - Float Variable
Default: 1
Maximum bound of output range
### Distance Function - Enum Variable
How distance to closest cells is calculated
Hybrid is EuclideanSquared + Manhattan
* Euclidean
* Euclidean Squared (Default)
* Manhattan
* Hybrid
* Max Axis
* Minkowski
### Value Index - Int Variable
Default: 0
Nth closest cell
## Cellular Distance
[[images/Cellular Distance.png]]
### Minkowski P - Hybrid Lookup
Default: 1.5
Only affects Minkowski distance function
1 = Manhattan
2 = Euclidean
### Jitter Modifier - Hybrid Lookup
Default: 1
Above 1.0 will cause grid artifacts
### Feature Scale - Float Variable
Default: 100
Effectively `1.0 / frequency`
### Output Min - Float Variable
Default: -1
Minimum bound of output range
### Output Max - Float Variable
Default: 1
Maximum bound of output range
### Distance Function - Enum Variable
How distance to closest cells is calculated
Hybrid is EuclideanSquared + Manhattan
* Euclidean
* Euclidean Squared (Default)
* Manhattan
* Hybrid
* Max Axis
* Minkowski
### Distance Index 0 - Int Variable
Default: 0
Nth closest cell
### Distance Index 1 - Int Variable
Default: 1
Nth closest cell
### Return Type - Enum Variable
How to combine Index 0 & Index 1
* Index0 (Default)
* Index0Add1
* Index0Sub1
* Index0Mul1
* Index0Div1
## Cellular Lookup
[[images/Cellular Lookup.png]]
### Lookup - Node Lookup
Used to generate cell values
### Minkowski P - Hybrid Lookup
Default: 1.5
Only affects Minkowski distance function
1 = Manhattan
2 = Euclidean
### Jitter Modifier - Hybrid Lookup
Default: 1
Above 1.0 will cause grid artifacts
### Feature Scale - Float Variable
Default: 100
Effectively `1.0 / frequency`
### Distance Function - Enum Variable
How distance to closest cells is calculated
Hybrid is EuclideanSquared + Manhattan
* Euclidean
* Euclidean Squared (Default)
* Manhattan
* Hybrid
* Max Axis
* Minkowski
## Open Simplex 2S
[[images/Open Simplex 2S.png]]
### Feature Scale - Float Variable
Default: 100
Effectively `1.0 / frequency`
### Output Min - Float Variable
Default: -1
Minimum bound of output range
### Output Max - Float Variable
Default: 1
Maximum bound of output range
