## Getting Started

There are 2 ways to use FastNoise 2, creating a node tree structure in code or importing a serialised node tree created using the NoiseTool.

This is creating a Simplex Fractal FBm with 5 octaves from code:

```
auto fnSimplex = FastNoise::New<FastNoise::Simplex>();
auto fnFractal = FastNoise::New<FastNoise::FractalFBm>();

fnFractal->SetSource( fnSimplex );
fnFractal->SetOctaveCount( 5 );
...
```

Here is the same Simplex Fractal FBm with 5 octaves but using serialised data from the NoiseTool:

```
FastNoise::SmartNode<> fnGenerator = FastNoise::NewFromEncodedNodeTree( "DQAFAAAAAAAAQAgAAAAAAD8AAAAAAA==" );
...
```

This is the node graph for the above from the NoiseTool

![](https://user-images.githubusercontent.com/1349548/90897006-72f16180-e3bc-11ea-8cc3-a68daed7b6c1.png)

After setup of a FastNoise node from the previous step here is an example of using it to generate a 16x16x16 volume of noise:

```
...
// Create an array of floats to store the noise output in
std::vector<float> noiseOutput(16 * 16 * 16);

// Generate a 16 x 16 x 16 area of noise
fnGenerator->GenUniformGrid3D(noiseOutput.data(), 0, 0, 0, 16, 16, 16, 0.2f, 1337);
int index = 0;

for (int z = 0; z < 16; z++)
{
    for (int y = 0; y < 16; y++)
    {
        for (int x = 0; x < 16; x++)
        {
            ProcessVoxelData(x, y, z, noiseOutput[index++]);			
        }			
    }
}
```