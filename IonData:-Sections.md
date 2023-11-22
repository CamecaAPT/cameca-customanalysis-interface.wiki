# Overview
The following is known data sections for the IonData object represented a reconstruction.

Position and Mass are required sections for a valid reconstruction APT file and will always be present.
IonType is computed based on the current ranges of an analysis set in IVAS. While not present as a section saved to the APT file, it will always be available to extensions.

Availability of other sections is dependent upon inclusion in the APT file at the time of reconstruction.

# Section Information
| [IonDataSectionName](https://github.com/CamecaAPT/cameca-customanalysis-interface/blob/main/Cameca.CustomAnalysis.Interface/Resources/IonData/IonDataSectionName.cs)| Section String | Description | Unit | Data Type | Notes |
|-|-|-|-|-|-|
| AmbientTemperature | "AmbTemp" | Ambient Temperature (C) | C | float |
| ApexZ | "zApex" | Apex (nm) | nm | float |
| CorrectedTimeOfFlight | "tofc" | Corrected Time of Flight (ns) | ns | float |
| DetectionRate | "erate" | Detection Rate (%/100) | %/100 | float |
| DetectorCoordinates | "Detector Coordinates" | Detector Coordinates (mm) | mm | [Vector2](https://learn.microsoft.com/en-us/dotnet/api/system.numerics.vector2) |
| DetectorX | "XDet_mm" | Detector X (mm) | mm | float |
| DetectorY | "YDet_mm" | Detector Y (mm) | mm | float |
| ElapsedTime | "tElapsed" | Elapsed Time (s) | s | float |
| EventNumber | "z" | Event # / 'Z' | | long |
| FractureGuard | "FractureGuard" | FEC Count | | ulong |
| IonType | "Ion Type" | A single byte integer encoding the type assigned to an ion. | | byte | Index into `IIonData.Ions` to retrieve ion information. `255` encodes an ion that has had no ion type assigned. |
| LaserPositionX | "laserx" | Laser Position X (µm) | µm | int |
| LaserPositionY | "lasery" | Laser Position Y (µm) | µm | int |
| LaserPositionZ | "laserz" | Laser Position Z (µm) | µm | int |
| LaserPower | "laserpower" | Laser Pulse Energy (nJ) | nJ | float |
| MappedXAngle | "mappedXAngle" | Mapped X Angle (deg) | deg | float |
| MappedYAngle | "mappedYAngle" | Mapped Y Angle (deg) | deg | float |
| Mass | "Mass" | Mass to Charge State Ratio (Da) | Da | float |
| Multiplicity | "Multiplicity" | Representation of Ions Per Pulse | | int | Contains the total number of recorded ion events for for a given pulse. Normally `1`, but for a sequence of records for a pulse with multiple recorded ions, the first ion record will have the total number of ions measures in that pulse, while the remaining records for that pulse will be `0`. <br/>Example: For 5 sequential pulses, the following number of ions were recorded per pulse: `{ 1, 1, 2, 3, 1 }`. This gives a total of 8 ions recorded over the 5 pulses. `Multiplicity` will report the following values for these 8 ion records: `{ 1, 1, 2, 0, 3, 0, 0, 1 }` |
| Noise | "Noise" | Noise (ppm/ns) | ppm/ns | float |
| Position | "Position" | Reconstructed Position (nm) | nm | [Vector3](https://learn.microsoft.com/en-us/dotnet/api/system.numerics.vector3) |
| Pressure | "Pres" | Pressure (torr) | torr | float |
| Pulse | "pulse" | Pulse number | | float | Combine with `PulsePrecisionDelta` to calculate real pulse number. Cast both to doubles and sum together. `double realPulseNumber = (double)Pulse + (double)PulsePrecisionDelta` |
| PulseDelta | "Pulse Delta" | Delta Pulse is the number of pulses since the last event | | int |
| PulsePrecisionDelta | "pulseDelta" | Difference between float and double of pulse | | short | A precision adjustment to be used on combination with `Pulse` |
| PulseFrequency | "freq" | Pulse Frequency (Hz) | Hz | float |
| PulseVoltage | "Pulse Voltage" | Aperture Voltage (V) | V | float |
| RawTimeOfFlight | "tof" | Raw Time of Flight (ns) | ns | float |
| ReconstructedX | "xs" | Reconstructed X (nm) | nm | float |
| ReconstructedY | "ys" | Reconstructed Y (nm) | nm | float |
| ReconstructedZ | "zs" | Reconstructed Z (nm) | nm | float |
| ReflectronVoltage | "Vref" | Reflectron Voltage (V) | V | float |
| SimOrigX | "xorig" | Initial X Position of Simulated Ion | | float |
| SimOrigY | "yorig" | Initial Y Position of Simulated Ion | | float |
| SimOrigZ | "zorig" | Initial Z Position of Simulated Ion | | float |
| StageMoveTime | "tstage" | Time since last stage move (s) | s | ulong |
| StagePositionX | "xstage" | Stage Position X (µm) | µm | int |
| StagePositionY | "ystage" | Stage Position Y (µm) | µm | int |
| StagePositionZ | "zstage" | Stage Position Z (µm) | µm | int |
| TargetDetectionRate | "TargetErate" | Target Detection Rate (%/100) | %/100 | float |
| TargetFlux | "TargetFlux" | Target Flux (%/µm²) | %/µm² | float |
| Temp | "Temp" | Specimen Temperature (K) | K | float |
| TimeOfFlight | "Time of Flight" | T0 subtracted Raw Time of Flight (ns) | ns | float |
| TipRadius | "rTip" | Tip Radius (nm) | nm | float |
| Uniformity | "Uniformity" | Uniformity | | float |
| Voltage | "Voltage" | Specimen Voltage (V) | V | float |
| ZSphereCorr | "zSphereCorr" | Z Sphere Corr (nm) | nm | float |

# Example
String constants for these section names are available using the IonDataSectionName class.
```csharp
using System.Numerics;  // For Vector3
// ...
var sectionChunksEnumerator = ionData.CreateSectionDataEnumerator(IonDataSectionName.Position, IonDataSectionName.Mass)
while (sectionChunksEnumerator.MoveNext())
{
  // Read section with the specified type
  var position = sectionChunksEnumerator.Current.ReadSectionData<Vector3>(IonDataSectionName.Position);
  var mass = sectionChunksEnumerator.Current.ReadSectionData<float>(IonDataSectionName.Mass);

  // ReadSectionData returns a direct memory references for high-performance access
  // Use .Span to access the data in a C# managed format that can be indexed to retrieve individual data elements
  Vector3 firstIonPosition = position.Span[0];
  float firstIonMass = mass.Span[0];
}
```

# Protected Sections
Sections generated by AP Suite are protected, and cannot be modified, deleted, or written to by a 3rd party extension. AP Suite may internally rely on these sections existing or being available in a specific format or with certain data.

❗ **All sections in the API IonDataSectionNames are protected** ❗

At the current time, there is no plans to allow writing to these sections. If there exists a need for one of these sections to exist, but be editable in a custom analysis, the current recommendation is to copy the section into a new custom section known to the custom analysis and perform anaysis upon that custom section instead.