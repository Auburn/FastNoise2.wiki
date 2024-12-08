# Domain Warp
## Domain Warp Simplex


### Source _- Node Lookup_

### Warp Amplitude `= 50.0f` _- Hybrid Lookup_
Maximum (euclidean) distance the position can be moved from it's original location
### Feature Scale `= 100.0f`
Effectively `1.0 / frequency`
### Type `= Standard` _- Enum_
Noise character style
* Standard (Default)
* Smooth
### Vectorization Scheme `= Orthogonal Gradient Matrix` _- Enum_
Construction used by the noise to produce a vector output
* Orthogonal Gradient Matrix (Default)
* Gradient Outer Product
## Domain Warp Gradient
Warps the input position using a simple uniform grid gradient, similar to perlin noise gradients.<br/>
The warped position is used when generating the attached source node<br/>
This node does not change the output value of the source node

### Source _- Node Lookup_

### Warp Amplitude `= 50.0f` _- Hybrid Lookup_
Maximum (euclidean) distance the position can be moved from it's original location
### Feature Scale `= 100.0f`
Effectively `1.0 / frequency`
## Domain Warp Fractal Progressive
The original input position is passed into the first domain warp octave<br/>
The warped output position from the previous octave is passed into<br/>
the next octave's input position and so on for each octave<br/>
The final position is used to generate the source node on the attached domain warp node

### Domain Warp Source _- Node Lookup_
Uses the algorithm from this domain warp node for each octave of the fractal
### Gain `= 0.5f` _- Hybrid Lookup_

### Weighted Strength `= 0.0f` _- Hybrid Lookup_

### Octaves `= 3`

### Lacunarity `= 2.0f`

## Domain Warp Fractal Independant
The original input position is passed into all domain warp octaves<br/>
The warped offset from all octaves is accumulated<br/>
and added to the original input position<br/>
This position is the used to generate the source node on the attached domain warp node

### Domain Warp Source _- Node Lookup_
Uses the algorithm from this domain warp node for each octave of the fractal
### Gain `= 0.5f` _- Hybrid Lookup_

### Weighted Strength `= 0.0f` _- Hybrid Lookup_

### Octaves `= 3`

### Lacunarity `= 2.0f`

