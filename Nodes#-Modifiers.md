# Modifiers
## Ping Pong
Creates flow patterns by 'ping-ponging' input values between extremes<br/>
Multiplies input values by the ping pong strength and reflects values<br/>
that would normally go beyond -1.0 or 1.0 and bounce back instead.<br/>
Produces smooth, flowing patterns similar to contour lines

### Source _- Node Lookup_

### Ping Pong Strength `= 2.0f` _- Hybrid Lookup_
Controls how dramatically values bounce between extremes<br/>
Higher values create more pronounced ping-pong effects
## Abs
Returns the absolute value of the source output.

### Source _- Node Lookup_

## Signed Square Root
Returns the square root of the absolute value of the source output,<br/>
preserving the original sign (signed square root).

### Source _- Node Lookup_

## Seed Offset
Offsets the input seed before passing it to the source generator.

### Source _- Node Lookup_

### Seed Offset `= 1`

## Convert RGBA8
Used for converting a float into a greyscale RGBA8 texture format output<br/>
Clamps the source output between Min/Max, scales it to 0-255, and packs the result<br/>
into an RGBA8 color stored in a float. RGB will be the same value, Alpha is always 255

### Source _- Node Lookup_

### Min `= -1.0f`

### Max `= 1.0f`

## Generator Cache
Caches the output of the source generator. If the same input coordinates and seed are<br/>
requested again, the cached value is returned, improving performance for complex source generators

### Source _- Node Lookup_

## Remap
Remaps the output value of the source generator from one range to another<br/>
Optionally clamps output to the To Min/Max range

### Source _- Node Lookup_

### From Min `= -1.0f` _- Hybrid Lookup_

### From Max `= 1.0f` _- Hybrid Lookup_

### To Min `= 0.0f` _- Hybrid Lookup_

### To Max `= 1.0f` _- Hybrid Lookup_

### Clamp Output `= False` _- Enum_
Clamp output between "To Min" & "To Max"
* False (Default)
* True
## Terrace
Cuts the input value into steps to give a terraced terrain effect

### Source _- Node Lookup_

### Smoothness `= 0.0f` _- Hybrid Lookup_
How smooth the transitions between steps are
### Step Count `= 1.0f`
Increasing the step count reduces the size of each step
