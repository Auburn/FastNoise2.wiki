# Node Graph Architecture

FastNoise2 is built around a **node graph** architecture. Rather than calling standalone functions to generate noise, you build a tree of interconnected nodes, then evaluate the root node to get the final result. This page explains why, how it works, and how to use it effectively.

## Why Nodes?

The node-based design exists to maximise SIMD performance. Modern CPUs can process 4, 8, or even 16 float values simultaneously using SIMD instructions (SSE, AVX, AVX512, NEON). FastNoise2 uses this to generate noise for multiple points in parallel.

The key insight is that **keeping intermediate values inside SIMD registers** is far faster than writing them to memory. In a traditional approach, you would:

1. Generate an array of Simplex noise values
2. Generate an array of Perlin noise values
3. Combine them in a separate pass

Each step reads/writes entire arrays from memory. With FastNoise2's node graph, the entire computation (generate Simplex + generate Perlin + combine) happens in a single fused pass. Intermediate values stay in SIMD registers, dramatically reducing memory bandwidth usage and improving throughput.

## Node Categories

### Generators

These are leaf nodes that produce noise values from input coordinates:

- **Coherent Noise** - Simplex, SuperSimplex, Perlin, Value
- **Cellular** - CellularValue, CellularDistance, CellularLookup
- **Basic** - Constant, White, Checkerboard, SineWave, Gradient, DistanceToPoint

### Fractals

Fractals take a source generator and evaluate it multiple times at different scales (octaves), combining the results:

- **FractalFBm** - Standard layered detail
- **FractalRidged** - Sharp ridges and valleys

### Operators

Combine two inputs with a mathematical operation:

- **Add, Subtract, Multiply, Divide, Modulus**
- **Min, Max** - Take the smaller/larger of two values
- **MinSmooth, MaxSmooth** - Smooth transitions between two values
- **Fade** - Blend between two inputs based on a third value
- **PowFloat, PowInt** - Raise a value to a power

### Modifiers

Transform the output of a single source:

- **Remap** - Rescale values from one range to another
- **Terrace** - Quantise into step levels
- **PingPong** - Bounce values between extremes
- **Abs, SignedSquareRoot** - Simple math transforms
- **SeedOffset** - Change the seed for a subtree
- **GeneratorCache** - Cache and reuse results
- **ConvertRGBA8** - Convert to packed RGBA8 colour format

### Domain Modifiers

Transform the input coordinates before they reach the source:

- **DomainScale** - Uniform scaling of all axes
- **DomainAxisScale** - Independent per-axis scaling
- **DomainOffset** - Shift coordinates
- **DomainRotate** - Rotate coordinates (2D/3D)
- **DomainRotatePlane** - Preset rotations to reduce axis-aligned artifacts
- **AddDimension, RemoveDimension** - Change the number of dimensions

### Domain Warps

A special category that distorts input coordinates using noise:

- **DomainWarpGradient, DomainWarpSimplex, DomainWarpSuperSimplex**
- **DomainWarpFractalProgressive, DomainWarpFractalIndependent**

## Input Types

Nodes have three types of inputs:

### Generator Source (required)

A connection that **must** be wired to another node. If not connected, the node cannot generate. Examples: `Fractal::SetSource()`, `DomainWarp::SetSource()`.

### Hybrid Source (optional)

An input that can be either a **constant float value** or a **generator node**. When set to a constant, it's as if a Constant node is connected. When set to a generator, the value varies spatially. Examples: `Fractal::SetGain()`, `DomainWarp::SetWarpAmplitude()`.

```cpp
// Constant gain
fractal->SetGain( 0.5f );

// Spatially varying gain driven by another noise source
auto gainNoise = FastNoise::New<FastNoise::Simplex>();
fractal->SetGain( gainNoise );
```

### Variables

Simple scalar parameters (float, int, enum) that are constant across all generated points. Examples: `Fractal::SetOctaveCount()`, `Cellular::SetDistanceFunction()`.

## Building Trees in Code

Here's an example of a more complex node tree:

```cpp
#include <FastNoise/FastNoise.h>

// Base noise: Simplex
auto simplex = FastNoise::New<FastNoise::Simplex>();
simplex->SetScale( 200.0f );  // large features

// Layer detail with FBm
auto fractal = FastNoise::New<FastNoise::FractalFBm>();
fractal->SetSource( simplex );
fractal->SetOctaveCount( 5 );
fractal->SetGain( 0.5f );
fractal->SetLacunarity( 2.0f );

// Add domain warping for organic distortion
auto warp = FastNoise::New<FastNoise::DomainWarpGradient>();
warp->SetSource( fractal );
warp->SetWarpAmplitude( 30.0f );

// Remap from [-1,1] to [0,1]
auto remap = FastNoise::New<FastNoise::Remap>();
remap->SetSource( warp );
remap->SetFromMin( -1.0f );
remap->SetFromMax( 1.0f );
remap->SetToMin( 0.0f );
remap->SetToMax( 1.0f );

// Generate from the ROOT node (remap), not from simplex!
std::vector<float> noise( 512 * 512 );
remap->GenUniformGrid2D( noise.data(), 0, 0, 512, 512, 1, 1, 1337 );
```

Always call generation on the **outermost** (root) node. Calling it on an inner node skips all nodes above it.

## Serialisation

Node trees can be serialised to compact encoded strings and deserialised at runtime. This enables:

1. **Node Editor workflow** - Design noise visually, export a string, load in your application
2. **Data-driven configuration** - Store noise setups in config files or databases
3. **Sharing** - Exchange noise configurations as simple strings

### Exporting from the Node Editor

In the [Node Editor](https://auburn.github.io/fastnoise2nodeeditor/), right-click a node title and select **Copy Encoded Node Tree**. This copies the entire tree rooted at that node.

### Loading in Code

```cpp
auto generator = FastNoise::NewFromEncodedNodeTree( "DQkGDA==" );
if( generator )
{
    // Use generator as normal
}
```

### Programmatic Serialisation

You can also serialise/deserialise programmatically using the Metadata system:

```cpp
#include <FastNoise/Metadata.h>

// Deserialise to editable NodeData
std::vector<std::unique_ptr<FastNoise::NodeData>> nodeDataStorage;
FastNoise::NodeData* rootData = FastNoise::Metadata::DeserialiseNodeData( encodedString, nodeDataStorage );

// Modify parameters...
rootData->variables[0] = 5.0f;

// Re-serialise
std::string newEncoded = FastNoise::Metadata::SerialiseNodeData( rootData );
```

## SIMD Feature Set

FastNoise2 compiles each node for multiple SIMD instruction sets (SSE2, SSE4.1, AVX2, AVX512, NEON, WASM SIMD) and selects the best one at runtime. All nodes in a tree must use the same SIMD level - this is enforced automatically when you connect nodes.

You can optionally limit the SIMD level:

```cpp
// Force SSE2 only (useful for cross-machine reproducibility)
auto node = FastNoise::New<FastNoise::Simplex>( FastSIMD::FeatureSet::SSE2 );
```

By default, `FastSIMD::FeatureSet::Max` is used, which auto-detects the best available level.

## The Metadata System

Every node type is registered with a `Metadata` instance that describes:

- The node's name and description
- All parameters (variables, sources, hybrids) with names, descriptions, types, and defaults
- Which category group the node belongs to

This metadata powers:
- The Node Editor UI (auto-generates parameter controls)
- Serialisation/deserialisation
- The auto-generated [Node Reference](./Nodes%23-Coherent-Noise) wiki pages
- Language bindings (C API, C#, Rust, etc.)

You can enumerate all node types at runtime:

```cpp
for( const FastNoise::Metadata* meta : FastNoise::Metadata::GetAll() )
{
    std::string name = FastNoise::Metadata::FormatMetadataNodeName( meta );
    // meta->description, meta->memberVariables, etc.
}
```
