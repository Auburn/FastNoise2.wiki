# Domain Warp
## Domain Warp Simplex
Warp the domain using a simplex grid<br/>
The warped position is used when generating the attached source node<br/>
This node does not change the output value of the source node<br/>
A higher quality domain warp compared to DomainWarpGradient at the cost of performance

### Source _- Node Lookup_

### Warp Amplitude `= 50.0f` _- Hybrid Lookup_
Maximum (euclidean) distance the position can be moved from it's original location
### Feature Scale `= 100.0f`
Effectively `1.0 / frequency`
### Seed Offset `= 0`
This value is added to the seed before generation<br/>
Doesn't affect the seed passed to child nodes<br/>
Useful if you have multiple nodes of the same type and want them to give different outputs
### X Amplitude Scaling `= 1.0f`

### Y Amplitude Scaling `= 1.0f`

### Z Amplitude Scaling `= 1.0f`

### W Amplitude Scaling `= 1.0f`

### Vectorization Scheme `= Orthogonal Gradient Matrix` _- Enum_
Construction used by the noise to produce a vector output
* Orthogonal Gradient Matrix (Default)
* Gradient Outer Product
## Domain Warp Super Simplex
Warp the domain using a smooth simplex grid<br/>
The warped position is used when generating the attached source node<br/>
This node does not change the output value of the source node<br/>
A higher quality smoother warp compared to DomainWarpSimplex at the cost of performance

### Source _- Node Lookup_

### Warp Amplitude `= 50.0f` _- Hybrid Lookup_
Maximum (euclidean) distance the position can be moved from it's original location
### Feature Scale `= 100.0f`
Effectively `1.0 / frequency`
### Seed Offset `= 0`
This value is added to the seed before generation<br/>
Doesn't affect the seed passed to child nodes<br/>
Useful if you have multiple nodes of the same type and want them to give different outputs
### X Amplitude Scaling `= 1.0f`

### Y Amplitude Scaling `= 1.0f`

### Z Amplitude Scaling `= 1.0f`

### W Amplitude Scaling `= 1.0f`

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
### Seed Offset `= 0`
This value is added to the seed before generation<br/>
Doesn't affect the seed passed to child nodes<br/>
Useful if you have multiple nodes of the same type and want them to give different outputs
### X Amplitude Scaling `= 1.0f`

### Y Amplitude Scaling `= 1.0f`

### Z Amplitude Scaling `= 1.0f`

### W Amplitude Scaling `= 1.0f`

## Domain Warp Fractal Progressive
The original input position is passed into the first domain warp octave<br/>
The warped output position from the previous octave is passed into<br/>
the next octave's input position and so on for each octave<br/>
The final position is used to generate the source node on the attached domain warp node

### Domain Warp Source _- Node Lookup_
Uses the algorithm from this domain warp node for each octave of the fractal
### Gain `= 0.5f` _- Hybrid Lookup_
Multiplier for how much each octave contributes to the final result<br/>
Lower values create smoother, more uniform noise<br/>
Higher values preserve more detail from smaller octaves
### Weighted Strength `= 0.0f` _- Hybrid Lookup_
Scales the contribution of higher octaves based on the output value of previous octaves<br/>
Low values from lower octaves reduces contribution from higher octaves<br/>
Setting this higher creates smoother output in low areas while retaining octave details in high areas
### Octaves `= 3`
Number of noise layers combined together<br/>
More octaves = more detail but slower generation<br/>
Each octave adds finer detail at higher frequencies
### Lacunarity `= 2.0f`
How much the frequency increases between octaves<br/>
2.0 = Each octave is twice as detailed as the previous<br/>
Higher values create more contrast between large and small features
## Domain Warp Fractal Independent
The original input position is passed into all domain warp octaves<br/>
The warped offset from all octaves is accumulated<br/>
and added to the original input position<br/>
This position is used to generate the source node on the attached domain warp node

### Domain Warp Source _- Node Lookup_
Uses the algorithm from this domain warp node for each octave of the fractal
### Gain `= 0.5f` _- Hybrid Lookup_
Multiplier for how much each octave contributes to the final result<br/>
Lower values create smoother, more uniform noise<br/>
Higher values preserve more detail from smaller octaves
### Weighted Strength `= 0.0f` _- Hybrid Lookup_
Scales the contribution of higher octaves based on the output value of previous octaves<br/>
Low values from lower octaves reduces contribution from higher octaves<br/>
Setting this higher creates smoother output in low areas while retaining octave details in high areas
### Octaves `= 3`
Number of noise layers combined together<br/>
More octaves = more detail but slower generation<br/>
Each octave adds finer detail at higher frequencies
### Lacunarity `= 2.0f`
How much the frequency increases between octaves<br/>
2.0 = Each octave is twice as detailed as the previous<br/>
Higher values create more contrast between large and small features
