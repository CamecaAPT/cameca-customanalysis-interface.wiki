# Adapter Extension
This is currently in pre-release will require a version of AP Suite greater than the current publicly available release 6.3.1.
If you want to develop a Python extension, please contact CAMECA to discuss options for pre-release software for the purpose of development.

A template exists for creating an extension that uses Anaconda to execute Python functions with data provided by AP Suite.
Follow the Quick Start guide to ensure that Visual Studio and the .NET SDK are install on your computer. Proceed through installation of templates.
Ensure that the latest pre-release template is installed by using a specific version number.

```
dotnet new install Cameca.Extensions.Templates::1.2.0-beta.2 --nuget-source https://pkgs.dev.azure.com/cameca/Extensions/_packaging/extensions-dev-preview/nuget/v3/index.json
```

In Visual Studio, create a new project and select the Custom Analysis (Python) template. On the first screen, ensure *Place solution and project in the same directory* is checked for the template to load correctly. They will in fact not be placed in the same directory, but this is a current template limitation. Fill out provided options and replace placeholder values.

The extension can be compiled immediately. If AP Suite is installed *Just for me* in the default location, then it can be launched from Visual Studio by clicking run. The extension will be copied to the correct location and loaded.

Try running AP Suite, opening an Analysis Tree, and finding and creating your custom analysis under the Custom Analysis section in the Analysis Tree context menu. Ensure that the analysis is created. A text box should be launched in the bottom panel of the application.

If everything works correction, return to Visual Studio. The entry point for the Python component will be under the PythonModules folder and be named the same as your analysis. There will be a `main` function with a `context` variable. This is the entry function that AP Suite will call, and AP Suite will inject a special context object for accessing data, and in some cases updating AP Suite. See below for more information regarding the `context` instance, or refer to the source in the Cameca.CustomAnalysis.PythonCore repository.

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
|---> ion_count : int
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
      |
      |---> Element
            |
            |---> name : str
            |---> atomic_number : int
            |---> isotopes : list[Isotope]
                  |
                  |---> Isotope
                        |
                        |---> name : str
                        |---> mass_number : int
                        |---> abundance : float
```
