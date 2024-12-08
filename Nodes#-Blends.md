# Blends
## Min


### LHS - Node Lookup

### RHS - Hybrid Lookup '= 0.0f`

## Max


### LHS - Node Lookup

### RHS - Hybrid Lookup '= 0.0f`

## Min Smooth
Quadratic Smooth Minimum
Smoothes the transition between the 2 inputs
For explanation see:
https://iquilezles.org/articles/smin/

### LHS - Node Lookup

### RHS - Hybrid Lookup '= 0.0f`

### Smoothness - Hybrid Lookup '= 0.1f`

## Max Smooth
Quadratic Smooth Maximum
Smoothes the transition between the 2 inputs
For explanation see:
https://iquilezles.org/articles/smin/

### LHS - Node Lookup

### RHS - Hybrid Lookup '= 0.0f`

### Smoothness - Hybrid Lookup '= 0.1f`

## Pow Float
Equivalent to std::powf( value, pow )

### Value - Hybrid Lookup '= 2.0f`

### Pow - Hybrid Lookup '= 2.0f`

## Pow Int
Faster than PowFloat node but only for int powers

### Value - Node Lookup

### Pow `= 2`

## Fade
Output fades between inputs A and B
Fade Min = 100% A
Fade Max = 100% B

### A - Node Lookup
From
### B - Node Lookup
To
### Fade - Hybrid Lookup '= 0.0f`

### Fade Min - Hybrid Lookup '= -1.0f`

### Fade Max - Hybrid Lookup '= 1.0f`

### Interpolation `= Linear`
Easing function
* Linear (Default)
* Hermite
* Quintic
