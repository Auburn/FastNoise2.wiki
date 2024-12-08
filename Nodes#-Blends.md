# Blends
## Min


### LHS _- Node Lookup_

### RHS `= 0.0f` _- Hybrid Lookup_

## Max


### LHS _- Node Lookup_

### RHS `= 0.0f` _- Hybrid Lookup_

## Min Smooth
Quadratic Smooth Minimum<br/>
Smoothes the transition between the 2 inputs<br/>
For explanation see:<br/>
https://iquilezles.org/articles/smin/

### LHS _- Node Lookup_

### RHS `= 0.0f` _- Hybrid Lookup_

### Smoothness `= 0.1f` _- Hybrid Lookup_

## Max Smooth
Quadratic Smooth Maximum<br/>
Smoothes the transition between the 2 inputs<br/>
For explanation see:<br/>
https://iquilezles.org/articles/smin/

### LHS _- Node Lookup_

### RHS `= 0.0f` _- Hybrid Lookup_

### Smoothness `= 0.1f` _- Hybrid Lookup_

## Pow Float
Equivalent to std::powf( value, pow )

### Value `= 2.0f` _- Hybrid Lookup_

### Pow `= 2.0f` _- Hybrid Lookup_

## Pow Int
Faster than PowFloat node but only for int powers

### Value _- Node Lookup_

### Pow `= 2`

## Fade
Output fades between inputs A and B<br/>
Fade Min = 100% A<br/>
Fade Max = 100% B

### A _- Node Lookup_
From
### B _- Node Lookup_
To
### Fade `= 0.0f` _- Hybrid Lookup_

### Fade Min `= -1.0f` _- Hybrid Lookup_

### Fade Max `= 1.0f` _- Hybrid Lookup_

### Interpolation `= Linear` _- Enum_
Easing function
* Linear (Default)
* Hermite
* Quintic
