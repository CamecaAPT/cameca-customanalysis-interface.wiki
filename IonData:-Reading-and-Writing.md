This section discusses code from the Cameca.CustomAnalysis.Utilties package. It is strongly recommended to utilize this package for ease of development. References are included here to keep common reference documentation in a single location.

The IIonData interface defines low-level methods for adding, removing, and modifying section. It also has tools to read and write section data.
These base methods in the API are designed to be comprehensive rather than simple to use. For example, IonData supports section data larger than the maximum value of a 32 bit integer (2,147,483,647). For this reason, and to avoid potential issues with memory utilization, the read/write methods in the core API use a chunk iterator pattern. Instead of reading or writing all data at once, sequential chunks of data (non-deterministic size) are returned one at a time. While a necessity to interface with AP Suite, this means that simply reading a section can involve a unwieldy amount of boilerplate code to loop over these these chunks, keep track of location, and process the data as it is returned. Writing data back has the same consideration. The methods to add or update section data also has more parameters than will commonly be necessary, and special care is required to not provide invalid combinations of arguments.

# Utilities
For this reason, the Cameca.CustomAnalysis.Utilities package contains [extension methods](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods) for IIonData that simplify data access for common scenarios. This includes methods for adding valid sections in concice ways, and reading and writing data directly from C# arrays.

❗ **Important**: by limiting to standard C# arrays, these data access methods are inherently unsafe and will throw exceptions for exceptionally large datasets (high 100s of millions to billions of ions). However, they dramatically simplify data access. If it is known that the extension will never be reasonably expected to support this size of data (an in-house only custom analysis where data size is known to never reach these limits), then these utility methods can dramatically simplify the analysis. If developing for public use or for potentially very large data set sizes, it is encouraged to become accustom to and make use of the chunked reading and writing methods to avoid the size limitations.

## Read/Write Extensions

### AddSection
```csharp
// Uses the AddSectionContext to concisely add valid sections of various types 
public static void AddSection(this IIonData ionData, AddSectionContext addContext);
// Add a basic one-to-one ion relationship section
public static void AddSection<T>(this IIonData ionData, string name) where T : unmanaged;
// Add a basic section containing text data (unrelated to each ion)
public static void AddStringSection(this IIonData ionData, string name);

```

### AddSectionContext
Data object with static factory methods for creating different types of sections. Each factory method accepts only the parameters required for adding a particular section and sets all other information automatically to avoid creating invalid sections.

```csharp
// Create sections of data that match the length of position/mass, where each data record corresponds to one ion
public static AddSectionContext CreateOneToOne<T>(string name, string unit = "", int valuesPerRecord = 1, bool isVirtual = false) where T : unmanaged;
public static AddSectionContext CreateOneToOne(string name, Type type, string unit = "", int valuesPerRecord = 1, bool isVirtual = false);
public static AddSectionContext CreateOneToOne(string name, int dataTypeSizeBits, string unit = "", int valuesPerRecord = 1, bool isVirtual = false);
// Create an ion unrelated fixed length section, requiring a specific number of records that will be written to the section to be provided
public static AddSectionContext CreateUnrelated<T>(string name, long recordCount, string unit = "", int valuesPerRecord = 1, bool isVirtual = false) where T : unmanaged;
public static AddSectionContext CreateUnrelated(string name, Type type, long recordCount, string unit = "", int valuesPerRecord = 1, bool isVirtual = false);
public static AddSectionContext CreateUnrelated(string name, long recordCount, int dataTypeSizeBits, string unit = "", int valuesPerRecord = 1, bool isVirtual = false);
// Create a string section, where the content of the section is an ion unrelated string
public static AddSectionContext CreateString(string name, int dataTypeSizeBits = 8, int length = 0, string unit = "", bool isVirtual = false);
public static AddSectionContext CreateString(string name, Encoding encoding, int length = 0, string unit = "", bool isVirtual = false);
```
String sections are especially useful for storing complext data objects in a serialized format such as JSON or XML. This can be used to write analysis data such as parameters or any other information unrelated to each individual ion in a seperate section. Further extension methods facilitate this use case

### AddSectionInNotExists
AddSection will throw if the section already exists. This is a safety measure to overwriting section header data that could cause a corrupted section.
Therefore, a safe pattern is to check if a section exists before trying to add. These methods are basic wrappers around AddSection (and extensions) that do just that.
If the section already exists, they return false. If the section did not exist, the section is added and they return true.
Currently, in almost every case it is recommended to use these methods instead of AddSection. It is likely that the base AddSection methods may be updated to this behavior and these be removed in the future.
```csharp
public static bool AddSectionIfNotExists<T>(this IIonData ionData, AddSectionContext addContext);
public static bool AddSectionIfNotExists<T>(this IIonData ionData, string name) where T : unmanaged;
public static bool AddStringSectionIfNotExists(this IIonData ionData, string name);
```

### Read/Write Common Size Section
Recall these will fail for exceptionally large data files
```csharp
// Reads the entire section data as an array
public static T[] ReadSectionToArray<T>(this IIonData ionData, string sectionName) where T : unmanaged;
// Reads a string section as a string (appling the appropriate encoding logic from the section header information). Returns null if section does not exist or is not a string section
public static string? ReadStringSection(this IIonData ionData, string sectionName);
// Reads a string section similar to ReadStringSection, then assuming it is a JSON string, deserializes the the given object. Returns null if not a JSON string in a string section
public static T? ReadJsonSection<T>(this IIonData ionData, string sectionName, JsonSerializerOptions? options = null) where T : class;

// Write a ReadOnlyMemory to the section (ReadOnlyMemory is a lowest common denominator for some high performance memory copies)
public static bool WriteSection<T>(this IIonData ionData, string sectionName, ReadOnlyMemory<T> data) where T : unmanaged;
// Writes the section from an array. Calls into WriteSection<T> but slightly more concisce overload that doesn't require an explicit cast to ReadOnlyMemory<T>
public static bool WriteSection<T>(this IIonData ionData, string sectionName, T[] data) where T : unmanaged;
// Writes text to a string data section. This always replaces/overwrites all previous data, not append. Read first and append manually before writing back if that behavior is required
public static bool WriteStringSection(this IIonData ionData, string sectionName, string content);
// Given an object instance, serializes it to JSON and writes the result to a string section.
public static bool WriteJsonSection<T>(this IIonData ionData, string sectionName, T value, JsonSerializerOptions? options = null) where T : class;
```

# Ensure Sections Availability
An implementation for a common pattern to lazy retrieve many AP Suite provided sections. By default, AP Suite generally only includes "Postion" and "Mass" sections in a reconstruction file. However, many other reconstruction sections ("branches") are available for inclusion in the reconstruction wizard. If a reconstruction record in AP Suite has stored reconstruction parameters and can locate the original experiment data file, then the reconstruction can be re-calculated to regenerated these additional sections even after an Analysis Tree is created.
The custom analysis API provides access to this tool with the IReconstructionSections interface. However, substantial repeatably code is required to check if the functionality is enabled and recalculate the section if possible, and to do the checks efficiently if the section already does exists. Doing this efficiently is important as this recalculation, and even the check for what sections are available for recalculation can be time consuming. The `EnsureSectionsAvailable` extension method in the Utilities package implements a standard pattern for doing this.

If a developer whats to read a "known" section (as mostly enumerated in IonDataSectionName), and the section is not Position, Mass, or IonTypes, as those are guaranteed to exists, then this method should generally be used. It attempts to first check if the requested section already exists in the IonData object. If so, it returns true. If not, it then checks if sufficient data is available to IReconstructionSections to recompute and add the missing sections. If not, it returns false. If information exists, it determine which sections need to be added (for performance to avoid copying any requested sections that do already exist), runs the method to recalculate the missing sections, and adds them to the IonData object. It then returns true on success.

The end result is that if the method returns true, all the requested sections are now guaranteed to exist in the IonData object. If it returns false, not all of the requested sections exists, and insufficient data exists to recalculate them. If false, a custom analysis should support failing gracefully as insufficient section information is available.

Inclusion of sections like Position, Mass, etc can be requested with no negative effect. They are guaranteed to already exist, so inclusion is redundant, but this can be clarifying for code when all required sections for some calculation can be listed.

⚠️ Note: that regardless of where this IonData is called, added sections that AP Suite recomputes include all the top level data, even if called from a child ROI node. This is an exception to the general rule that an IonData object only considers the filtered data.

## Example
```csharp
// We need the Multiplicity section data (not generally included in reconstructions by default)
string[] requiredSections = new string[] { IonDataSectionName.Position, IonDataSectionName.Mass, IonDataSectionName.Multiplicity };

// Must be injected in the analysis constructor. See other documentation for details to resolve this service. 
// IReconstructionSections? reconstructionSections = ...;

// Method is async an must be awaited
bool allSectionsAvailable = await ionData.EnsureSectionsAvailable(requiredSections, reconstructionSections);
if (!allSectionsAvailable)
{
	// Handle the case where all sections are not available
	return;
}

// At this point we know we can read multiplicity safely
int[] multiplicityArray = ionData.ReadSectionToArray<int>(IonDataSectionName.Multiplicity);

// or
foreach (var chunk in ionData.CreateSectionDataEnumerable(requiredSections))
{
  // All required sections are available here
 var position = chunk.ReadSectionData<Vector3>(IonDataSectionName.Position);
 var multiplicity = chunk.ReadSectionData<int>(IonDataSectionName.Multiplicity);
}
```

# Example
Create a section of randomized mass. This examples assume a method exists to shuffle a collection in place (for example a Fisher–Yates shuffle implementation).
```csharp
// Create a randomized mass section if it does not exists
ionData.AddSectionIfNotExists<float>(AddSectionContext.CreateOneToOne<float>("RandomizedMass", unit: "Da"));
float[] mass = ionData.ReadSectionToArray<float>(IonDataSectionName.Mass);  // Recall this will fail for exceptionally large data files
Shuffle(mass); // Requires a Shuffle() implementation
ionData.WriteSection("RandomizedMass", mass);
```