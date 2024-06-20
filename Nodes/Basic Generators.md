# Basic Generators
## Constant
[[images/Constant.png]]
### Value - Float Variable
Default: 1
Constant output
## White
[[images/White.png]]
### Output Min - Float Variable
Default: -1
Minimum bound of output range
### Output Max - Float Variable
Default: 1
Maximum bound of output range
## Checkerboard
[[images/Checkerboard.png]]
### Feature Scale - Float Variable
Default: 100
Effectively `1.0 / frequency`
### Output Min - Float Variable
Default: -1
Minimum bound of output range
### Output Max - Float Variable
Default: 1
Maximum bound of output range
## Sine Wave
[[images/Sine Wave.png]]
### Feature Scale - Float Variable
Default: 100
Effectively `1.0 / frequency`
### Output Min - Float Variable
Default: -1
Minimum bound of output range
### Output Max - Float Variable
Default: 1
Maximum bound of output range
## Position Output
[[images/Position Output.png]]
### Multiplier - Float Variable
Default: 0
Read node description
### Multiplier - Float Variable
Default: 0
Read node description
### Multiplier - Float Variable
Default: 0
Read node description
### Multiplier - Float Variable
Default: 0
Read node description
### Offset - Float Variable
Default: 0
Read node description
### Offset - Float Variable
Default: 0
Read node description
### Offset - Float Variable
Default: 0
Read node description
### Offset - Float Variable
Default: 0
Read node description
## Distance To Point
[[images/Distance To Point.png]]
### Point - Hybrid Lookup
Default: 0
Point in current domain space
### Point - Hybrid Lookup
Default: 0
Point in current domain space
### Point - Hybrid Lookup
Default: 0
Point in current domain space
### Point - Hybrid Lookup
Default: 0
Point in current domain space
### Minkowski P - Hybrid Lookup
Default: 1.5
Only affects Minkowski distance function
1 = Manhattan
2 = Euclidean
### Distance Function - Enum Variable

* Euclidean (Default)
* Euclidean Squared
* Manhattan
* Hybrid
* Max Axis
* Minkowski
