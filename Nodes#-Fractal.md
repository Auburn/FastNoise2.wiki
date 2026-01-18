# Fractal
## Fractal FBm
Fractional Brownian Motion - Builds up realistic natural textures<br/>
Combines multiple octaves where each adds progressively finer detail<br/>
Creates smooth, flowing patterns ideal for terrain, clouds, and organic textures<br/>
Each octave's contribution decreases by the Gain amount

### Source _- Node Lookup_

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
## Fractal Ridged
Creates sharp ridges and valleys by inverting and combining noise octaves<br/>
Produces dramatic mountain-like terrain with defined peaks and canyons<br/>
Higher octaves sharpen the ridges rather than adding smooth detail<br/>
Perfect for creating realistic mountain ranges and rocky formations

### Source _- Node Lookup_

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
