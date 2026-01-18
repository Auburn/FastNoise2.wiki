# Domain Modifiers
## Domain Scale
Scales the input coordinates uniformly before passing them to the source generator.

### Source _- Node Lookup_

### Scaling `= 1.0f`

## Domain Offset
Adds an offset to the input coordinates before passing them to the source generator<br/>
Doesn't add or remove dimensions

### Source _- Node Lookup_

### Offset `= 0.0f` _- Hybrid Lookup_

### Offset `= 0.0f` _- Hybrid Lookup_

### Offset `= 0.0f` _- Hybrid Lookup_

### Offset `= 0.0f` _- Hybrid Lookup_

## Domain Rotate
Rotates the input coordinates around the origin before passing them to the source generator<br/>
For 2D input coordinates a 2D rotation with Yaw is performed if Pitch and Roll are 0, otherwise a 3D rotation is performed<br/>
For 3D input coordinates a 3D rotation is performed<br/>
For 4D input coordinates no rotation is applied

### Source _- Node Lookup_

### Yaw `= 0.0f`

### Pitch `= 0.0f`

### Roll `= 0.0f`

## Domain Axis Scale
Scales each axis of the input coordinates independently before passing them to the source generator.

### Source _- Node Lookup_

### X Scaling `= 1.0f`

### Y Scaling `= 1.0f`

### Z Scaling `= 1.0f`

### W Scaling `= 1.0f`

## Add Dimension
Adds a dimension to the input coordinates, new dimension is always the last dimension<br/>
The coordinates with the new dimension are passed to the source generator

### Source _- Node Lookup_

### New Dimension Position `= 0.0f` _- Hybrid Lookup_
The position of the new dimension
## Remove Dimension
Removes the specified dimension from the input coordinates before passing them to the source generator

### Source _- Node Lookup_

### Remove Dimension `= Y` _- Enum_

* X
* Y (Default)
* Z
* W
## Domain Rotate Plane
Applies preset rotation to improve noise in specific 3D planes. Faster than DomainRotate.<br/>
This helps reduce axis aligned artifacts in 3D noise for the specified plane.<br/>
For 2D input coordinates a 3rd dimension is added and the noise is optimized for the XY plane<br/>
For 4D input coordinates only the first 3 dimensions are rotated, the 4th dimension is passed through unchanged

### Source _- Node Lookup_

### Rotation Type `= Improve XY Planes` _- Enum_

* Improve XY Planes (Default)
* Improve XZ Planes
