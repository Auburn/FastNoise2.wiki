# Basic Generators
## Constant


[[images/Constant.png]]
### Value `= 1.0f`
Constant output
## White
White noise generator

[[images/White.png]]
### Output Min `= -1.0f`
Minimum bound of output range
### Output Max `= 1.0f`
Maximum bound of output range
## Checkerboard
Outputs checkerboard pattern

[[images/Checkerboard.png]]
### Feature Scale `= 100.0f`
Effectively `1.0 / frequency`
### Output Min `= -1.0f`
Minimum bound of output range
### Output Max `= 1.0f`
Maximum bound of output range
## Sine Wave
Outputs sine wave

[[images/Sine Wave.png]]
### Feature Scale `= 100.0f`
Effectively `1.0 / frequency`
### Output Min `= -1.0f`
Minimum bound of output range
### Output Max `= 1.0f`
Maximum bound of output range
## Position Output
Takes the input position and does the following per dimension
(input + offset) * multiplier
The output is the sum of all results

[[images/Position Output.png]]
### X Multiplier `= 0.0f`
Read node description
### Y Multiplier `= 0.0f`
Read node description
### Z Multiplier `= 0.0f`
Read node description
### W Multiplier `= 0.0f`
Read node description
### X Offset `= 0.0f`
Read node description
### Y Offset `= 0.0f`
Read node description
### Z Offset `= 0.0f`
Read node description
### W Offset `= 0.0f`
Read node description
## Distance To Point
Outputs distance between point and input position

[[images/Distance To Point.png]]
### Point - Hybrid Lookup
Default: 0.0
Point in current domain space
### Point - Hybrid Lookup
Default: 0.0
Point in current domain space
### Point - Hybrid Lookup
Default: 0.0
Point in current domain space
### Point - Hybrid Lookup
Default: 0.0
Point in current domain space
### Minkowski P - Hybrid Lookup
Default: 1.5
Only affects Minkowski distance function
1 = Manhattan
2 = Euclidean
### Distance Function `= Euclidean`

* Euclidean (Default)
* Euclidean Squared
* Manhattan
* Hybrid
* Max Axis
* Minkowski
