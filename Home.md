# FastNoise2

FastNoise2 is a modular, node-based noise generation library built using SIMD for maximum performance. It is written in modern C++17 and designed with ease of use and flexibilty in mind.

Noise node graphs can be created in code or with the included visual [Node Editor](https://auburn.github.io/fastnoise2nodeeditor/) tool. If you just need basic coherent noise, you can generate it from a single Simplex or Perlin node in a few lines of code.

## Quick Start

```cpp
#include <FastNoise/FastNoise.h>
#include <vector>

// Create a Simplex FBm fractal
auto simplex = FastNoise::New<FastNoise::Simplex>();
auto fractal = FastNoise::New<FastNoise::FractalFBm>();
fractal->SetSource( simplex );
fractal->SetOctaveCount( 5 );

// Generate a 16x16x16 grid of 3D noise
std::vector<float> noise( 16 * 16 * 16 );
fractal->GenUniformGrid3D( noise.data(), 0, 0, 0, 16, 16, 16, 1, 1, 1337 );

int index = 0;
for( int z = 0; z < 16; z++ )
{
    for( int y = 0; y < 16; y++ )
    {
        for( int x = 0; x < 16; x++ )
        {
            // Process the voxel noise however you need for your use case
            // Create a terrain mesh using marching cubes, etc.
            ProcessVoxelData( x, y, z, noiseOutput[index++] );			
        }
    }
}
```

Or load a string encoded node tree created in the Node Editor:

```cpp
auto generator = FastNoise::NewFromEncodedNodeTree( "DQkGDA==" );
```

## Documentation

### Setup
- [Compiling FastNoise2](./Compiling-FastNoise2) - Build from source with CMake
- [Including the Library in Your Project](./Including-the-library-in-your-project) - CMake and Visual Studio integration

### Guides
- [Getting Started](./Getting-started-using-FastNoise2) - Create node trees, generate noise, use the Node Editor
- [Understanding Noise Types](./Understanding-Noise-Types) - How different noise algorithms work and when to use each
- [Node Graph Architecture](./Node-Graph-Architecture) - Why nodes, how they compose, and how serialisation works

### Node Reference (auto-generated)
- [Basic Generators](./Nodes%23-Basic-Generators) - Constant, White, Checkerboard, SineWave, Gradient, DistanceToPoint
- [Coherent Noise](./Nodes%23-Coherent-Noise) - Simplex, SuperSimplex, Perlin, Value, Cellular
- [Fractal](./Nodes%23-Fractal) - FBm, Ridged
- [Operators](./Nodes%23-Operators) - Add, Subtract, Multiply, Divide, Modulus
- [Blends](./Nodes%23-Blends) - Min, Max, SmoothMin, SmoothMax, Fade, Pow
- [Modifiers](./Nodes%23-Modifiers) - Remap, Terrace, PingPong, SeedOffset, Cache, and more
- [Domain Modifiers](./Nodes%23-Domain-Modifiers) - Scale, Offset, Rotate, Axis Scale, Add/Remove Dimension
- [Domain Warp](./Nodes%23-Domain-Warp) - Gradient, Simplex, SuperSimplex, Fractal variants

### Other
- [FAQ](./FAQ) - Common questions and troubleshooting

## Links

- [GitHub Repository](https://github.com/Auburn/FastNoise2)
- [Node Editor (Web)](https://auburn.github.io/fastnoise2nodeeditor/)
- [Desktop Releases](https://github.com/Auburn/FastNoise2/releases/latest)
- [Performance Benchmarks](https://auburn.github.io/fastnoise2benchmarking/)
- [Discord Community](https://discord.gg/SHVaVfV)
- [FastNoise Lite](https://github.com/Auburn/FastNoiseLite) - Simpler single-header alternative for basic noise needs
