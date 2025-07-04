# Creating AP Suite Extensions Using Python

A template exists for creating an extension that uses Anaconda to execute Python functions with data provided by AP Suite.
Follow the [Quick Start](https://github.com/CamecaAPT/cameca-customanalysis-interface/wiki/Quick-Start) guide to ensure that Visual Studio and the .NET SDK are install on your computer. Proceed through installation of templates.

Ensure that the latest templates are installed.
```
dotnet new install Cameca.Extensions.Templates --nuget-source https://pkgs.dev.azure.com/cameca/Extensions/_packaging/extensions-dev/nuget/v3/index.json
```

⚠️ The latest versions of Python may not always be supported by Cameca.CustomAnalysis.PythonCore dependency. The PythonCore library references [QuantConnect.pythonnet](https://www.nuget.org/packages/QuantConnect.pythonnet), which may need to be added and updated independently to a more recent version to support new versions of Python or Anaconda. A good faith effort will be made to keep the PythonCore updated with recent versions of this dependency. If the latest version of the pythonnet library is not functioning with a new version of Python or Anaconda, then try installing a previous version by finding your distributions archive of earlier releases.

## Migration
Ealier versions of the Python core library only supported Anaconda Python distributions. Beginning with version 1.6.0, this Anaconda specific registration has been deprecated, and a new system has been implemented that can support a normal Python installation, while still providing enough configuration options to continue to support an Anaconda distributio if desired. This takes advantage of new extension features to register custom configuration menus in AP Suite. To upgrade a previous Python extension to use this new approach, local the file ending with *Module.cs and make the following changes in the indicated methods. The name passed to `InitializePythonDistribution` will be the label used in the AP Suite Configuration menu.

```diff
public class CustomAnalysisModule : IModule
{
    public void RegisterTypes(IContainerRegistry containerRegistry)
    {
-        var envFilePath = Path.Join(Path.GetDirectoryName(Assembly.GetExecutingAssembly().Location), "environment.yml");
-        containerRegistry.RegisterAnacondaDistribution(envFilePath: envFilePath, fallbackToBase: true);
+        containerRegistry.RegisterPythonDistribution();
    }

    public void OnInitialized(IContainerProvider containerProvider)
    {
+        containerProvider.InitializePythonDistribution("Custom Analysis - Python Options");
    }
}
```

## Configuration

Extensions with this change will no longer automatically detect Python on the user machine. This proved to be a brittle solution and provided no recourse if the Python distribution on the machine was not configured exactly as expected. See the [Configuration](https://github.com/CamecaAPT/cameca-customanalysis-interface/wiki/Python:-Configuration) page for user instructions on setting up the Python environment for an extension.

## Create the extension

In Visual Studio, create a new project and select the Custom Analysis (Python) template. On the first screen, ensure *Place solution and project in the same directory* is checked for the template to load correctly. They will in fact not be placed in the same directory, but this is a current template limitation. Fill out provided options and replace placeholder values.

The extension can be compiled immediately. If AP Suite is installed *Just for me* in the default location, then it can be launched from Visual Studio by clicking run. The extension will be copied to the correct location and loaded.

Try running AP Suite, opening an Analysis Tree, and finding and creating your custom analysis under the Custom Analysis section in the Analysis Tree 
context menu. Ensure that the analysis is created. A text box should be launched in the bottom panel of the application.

## Add Python

If everything works correction, return to Visual Studio. The entry point for the Python component will be under the PythonModules folder and be named the same as your analysis. There will be a `main` function with a `context` variable. This is the entry function that AP Suite will call, and AP Suite will inject a special context object for accessing data, and in some cases updating AP Suite. See below for more information regarding the `context` instance, or refer to the source in the Cameca.CustomAnalysis.PythonCore repository.

Place all Python source files in this directory. When the extension is triggered or requires update, the main function with the provided context instance will be called. This extension optionally acts as a "Data Filter". From the main function, optionally return a collection of ion indices. The indicated ions defined by index will be selected and "returned" in AP Suite for further analysis. Try returning some indexes, then creating a new analysis from the Python custom analysis item in the Analysis Tree in AP Suite. For best performance, try to always return a numpy array of np.dtype=np.uint64

Example: Return a random sample of ions from the data
```python
import numpy as np

def main(context):
  # Create a random number generator and seed for consistency of selection on re-runs
  rng = np.random.default_rng(seed=0)

  # Number of ions to randomly select
  count = 10_000

  # Use the provided context to ensure we don't select ions not avaialable
  max_value = context.ion_count

  # Generate a random sample of indices without repetition
  indices = rng.choice(np.arange(0, max_value, dtype=np.uint64), size=count, replace=False)

  # Return the random
  return indices
```

## Configuration
The template will have a root C# class with a "Properties" suffix. This is a basic class that can be used to populate the "Properties" pane in AP Suite. Follow the comment example from the template to add a configurable property. Currently, there is no advanced conversion from the AP Suite native .NET environment to Python, but basic data types should generally be converted properly. Adding properties for strings, numbers, or booleans should all generally work fine. These vales can be accessed in Python through `context.properties`

Example:
If the Properties class has a "Count" property, access the current value from the Python script with dot notation. The property name should match the C# class, and is case sensitive
```python
count = context.properties.Count
```

## Environment
To ensure that users have any required 3rd party dependency libraries required to support the extension, use Anaconda environments. Recommend creating and distributing an environment by exporting a definition yml file.
```
conda env create -f environment.yml
```
Optionally manually remove the local machine specific `prefix:` as that is local to the generating computer, but it should be fine to leave it in as well. The name of the environment can also be set. Ensure that the very first line is the `name:` key so the extension can identify the environment.

Note that the template includes a placeholder environment.yml file. If the `name` is set in this file, the provided environment will be used to run the extension. This file will be distributed with the extension. Recommend providing instructions for using this file to create any required environment on end user system.

In the future the extension should be able to automatically create the environment if missing, so try to create an export of the environment where the Python code is tested and functions, replacing the placeholder environment.yml file.

## Distribution
Open a command line in the folderof the main C# project (note this is a level higher than the PythonModule folder where all your scripts should be placed). Pack the project into a NuGet file with the following. Replace Version. Version property should always be unique and incrementing for subsequent packaging.

```
dotnet pack /p:Version=1.0.0
```

A file with your project name will be created, for example MyPythonExtension.nupkg. This file can be given to other user, where it can be installed in AP Suite though the Configuration > Extensions screen. See user guide for details.

## Write data back to AP Suite
Data can be written to AP Suite by writing or updating a `section`. Certain expected sections known to AP Suite are protected and are read-only. This mainly includes section names from the [following file](https://github.com/CamecaAPT/cameca-customanalysis-interface/blob/develop/Cameca.CustomAnalysis.Interface/Resources/IonData/IonDataSectionName.cs) in the common extension interface project. Other arbitrary section names can be used.
```python
import numpy as np

def main(context):
  # Create a column array with one uint16 value per record that will be used to encode ions phase
  phase_id = np.zeros((context.ion_count, 1), dtype=np.uint16)

  # Create or replace a "PhaseId" section
  context.sections["PhaseId"] = phase_id
```

### Dedicated Analysis Data Section

Note that these sections are global to the entire analysis tree in AP Suite. Any analysis can read or write these sections. A custom analysis is generally assumed to be able to be created multiple times in an analysis tree, so if a custom analysis write a section with a fixed name, then all copies of that analysis in the tree will overwrite the same data section.

To allow a controlled method of data isolation per analysis, AP Suite will define a single unique section per custom analysis. This can be assumed to be isolated per copy of the analysis. We recommend using the section as the default place to store analysis data to avoid risks of another custom analysis overwriting your result. To facilitate this, read and write to the specially defined `context.sections.analysis_data` property.

```python
import numpy as np

def main(context):
  # Create a column array with one uint16 value per record that will be used to encode ions phase
  phase_id = np.zeros((context.ion_count, 1), dtype=np.uint16)

  # Write to the provided isolated analysis data section for the current copy of the analysis
  context.sections.analysis_data = phase_id
```

### Properties
The context object has a field called "properties". This exposes values that can be edited in the Properties panel when the analysis is selected in AP Suite. To customize these values for your own extension, find the [{AnalysisName}Properties.cs](https://github.com/CamecaAPT/cameca-extensions-templates/blob/release/v1.2.0/Cameca.Extensions.Templates/PythonCustomAnalysis/ProjectNamePlaceholder/SanitizedNamePlaceholderProperties.cs) file in your extension. Use the example comment to add "Bindable Properties". These properties will be displayed in the analysis "Properties" window with appropriate editors generated for the data type. These can then be accessed from the Python extension.

#### Example
```csharp
public class SanitizedNamePlaceholderProperties : BindableBase
{
    // Note the private backing variable and the public property that calls SetProperty when set
    private int count;
    [Display(Name = "Ion Count")]
    public int Count
    {
        get => count;
        set => SetProperty(ref count, value);
    }
}
```

```python
def main(context):
  # Note the capitalization: this is directly accessing the public property, so capitalization must match
  print(context.properties.Count)
```

### Work in progress context diagram
```
context
|
|---> filename : str
|
|---> sections : Sections
|     |
|     |---> get_section(name: str) -> Section
|           |
|           |---> name : str
|           |---> data : list
|
|---> ions: list[IonInfo]
|     |
|     |---> IonInfo
|           |
|           |---> name : str
|           |---> formula : dict[str, int] (keys are standard case-sensitive element abbreviations)
|           |---> volume : float
|           |---> count : int
|
|---> ion_ranges: list[IonRange]
|     |
|     |---> IonRange
|           |
|           |---> name : str
|           |---> formula : dict[str, int] (keys are standard case-sensitive element abbreviations)
|           |---> volume : float
|           |---> min : float
|           |---> max : float
|           |---> color : Color
|
|---> ion_count : int
|
|---> chart: Mapping[str, Points] (chart maintains a mapping of objects to be displayed in the main chart. ex: context.chart["my_points"] = Points(...) )
|     |
|     |---> Points(positions: np.ndarray, color: Optional[Color] = None, visible: bool = True)
|           |
|           |---> positions: np.ndarray[shape=(n, 3), dtype=np.float32] (CAUTION: defaults are commonly np.float64, but this *must* be dtype=np.float32)
|           |---> color: [float, float, float, float] (a tuple(red,green,blue,alpha) where each is a float between 0 and 1)
|           |---> visible: bool
|
|---> extents : Extents
|     |
|     |---> min : Vector
|     |     |
|     |     |---> x : float
|     |     |---> y : float
|     |     |---> z : float
|     |
|     |---> max : Vector
|           |
|           |---> x : float
|           |---> y : float
|           |---> z : float
|
|---> elements : list[Element]
|     |
|     |---> Element
|           |
|           |---> name : str
|           |---> atomic_number : int
|           |---> isotopes : list[Isotope]
|                 |
|                 |---> Isotope
|                       |
|                       |---> name : str
|                       |---> mass_number : int
|                       |---> abundance : float
|
|---> properties : object
      | * see Properties section above *
```
