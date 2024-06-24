# Blends
## Add


[[images/Add.png]]
### LHS - Node Lookup

### RHS - Hybrid Lookup
Default: 0.0

## Subtract


[[images/Subtract.png]]
### LHS - Hybrid Lookup
Default: 0.0

### RHS - Hybrid Lookup
Default: 0.0

## Multiply


[[images/Multiply.png]]
### LHS - Node Lookup

### RHS - Hybrid Lookup
Default: 0.0

## Divide


[[images/Divide.png]]
### LHS - Hybrid Lookup
Default: 0.0

### RHS - Hybrid Lookup
Default: 0.0

## Min


[[images/Min.png]]
### LHS - Node Lookup

### RHS - Hybrid Lookup
Default: 0.0

## Max


[[images/Max.png]]
### LHS - Node Lookup

### RHS - Hybrid Lookup
Default: 0.0

## Min Smooth
Quadratic Smooth Minimum
Smoothes the transition between the 2 inputs
For explanation see:
https://iquilezles.org/articles/smin/

[[images/Min Smooth.png]]
### LHS - Node Lookup

### RHS - Hybrid Lookup
Default: 0.0

### Smoothness - Hybrid Lookup
Default: 0.1

## Max Smooth
Quadratic Smooth Maximum
Smoothes the transition between the 2 inputs
For explanation see:
https://iquilezles.org/articles/smin/

[[images/Max Smooth.png]]
### LHS - Node Lookup

### RHS - Hybrid Lookup
Default: 0.0

### Smoothness - Hybrid Lookup
Default: 0.1

## Pow Float
Equivalent to std::powf( value, pow )

[[images/Pow Float.png]]
### Value - Hybrid Lookup
Default: 2.0

### Pow - Hybrid Lookup
Default: 2.0

## Pow Int
Faster than PowFloat node but only for int powers

[[images/Pow Int.png]]
### Value - Node Lookup

### Pow `= 2`

## Fade
Output fades between inputs A and B
Fade Min = 100% A
Fade Max = 100% B

[[images/Fade.png]]
### A - Node Lookup
From
### B - Node Lookup
To
### Fade - Hybrid Lookup
Default: 0.0

### Fade Min - Hybrid Lookup
Default: -1.0

### Fade Max - Hybrid Lookup
Default: 1.0

### Interpolation `= Linear`
Easing function
* Linear (Default)
* Hermite
* Quintic
