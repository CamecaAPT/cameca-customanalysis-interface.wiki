# Custom Reconstructions (modifying Position/Mass)

A fundamental design principle of AP Suite is that a "reconstruction" is defined by a fixed set of reconstruction ion positions and mass/charge values. This is a deeply embedded design, and deviation from this pattern would required substantial architecture changes in AP Suite, reconstruction, analysis algorithms, and workflows.

Therefore, editing the AP Suite generated reconstruction in place by modifying the Position or Mass section is not supported. This includes adding or removing ion records.

This means there is no current direct support for a custom reconstruction algorithm that uses the existing reconstruction as a starting point. If it is desired to modify this data, recall that AP Suite requires that the output should be considered a new reconstruction. This can therefore currently only be accomplished through the creation of a new APT file.

To facility this, and IAptFileBuilder has been added to the custom analysis API. This provides a relatively simply method for directly writing out a new APT file. This file can then be (manually) imported into AP Suite as the new reconstruction.
An outstanding planned feature is to support API access to imports to allow this to create new imported reconstruction entirely through code.

## Example
```csharp
using System.Numerics;
// IAptFileBuilderFactory aptFileBuilderFactory = ...; // Made available by AP Suite and injected into the analysis

// `position` can be a collection of Vector3, or a 1D collection of float, where each three contiguous floats represent x, y, and z coordinates
Vector3[] position = new Vector3[] { new Vector3(0f, 0f, 0f), new Vector3(1f, 1f, 1f) };
// Alternative: float[] position = new float[] { 0f, 0f, 0f, 1f, 1f, 1f };

// `mass` is a collection of float
float[] mass = new float[] { 0f, 1f };

using (Stream fileStream = File.Open("example.apt", FileMode.Create))
using (IAptFileBuilder aptFileBuilder = aptFileBuilderFactory.CreateAptFileBuilder())
{
  aptFileBuilder.AddPositionSection(position);
  aptFileBuilder.AddMassSection(mass);

  // Writes the new APT file to the file stream
  aptFileBuilder.Write(fileStream);
}
```