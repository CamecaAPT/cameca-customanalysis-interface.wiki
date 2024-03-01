This guide will walk you through getting started creating your first custom analysis for CAMECA AP Suite. By the end of this guide, you should have a functional extension that can be loaded into AP Suite. To keep it very simple, we will be implementing a simple ion count analysis that will display a table containing the outputs of each ions.

### Required software setup
1. Ensure that either AP Suite 6.3.0+ or IVAS 6.3.0+ are installed and licensed. See [www.atomprobe.com](https://www.atomprobe.com/keyaptlinks/apsuite6) for download or contact CAMECA for more assistance if necessary.
2. Ensure that Visual Studio 2022 is installed.  Download at [visualstudio.microsoft.com](https://visualstudio.microsoft.com/vs/community/). Community edition is free and sufficient for extension development. During installation, ensure that the _.NET desktop development_ workload is installed.

### Install templates
CAMECA has publish a few templates to help users quickly get started developing AP Suite extensions. To install the template package, open a command terminal (PowerShell or Command Prompt) and run the following.
```
dotnet new install Cameca.Extensions.Templates --nuget-source https://pkgs.dev.azure.com/cameca/Extensions/_packaging/extensions-dev-preview/nuget/v3/index.json
```

<details>
<summary>More Details</summary>

---
The [dotnet new](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-new) is the .NET CLI templating system. This command installs additional templates for future use from the CAMECA Extension Templates package that is hosted in a NuGet feed on myget.org.

You should see the following line as part of the output: `Success: Cameca.Extensions.Templates installed the following templates:`

At this point, you can additionally run `dotnet new list` to see all available templates.

---
</details>

### Create a Project
Open Visual Studio 2022. From the staring window, select _Create a new project_. Scroll down or search for "AP Suite" and locate the three templates in the _Create a new project_ window. Select _AP Suite Custom Analysis (Tab View)_ and click _Next_.
<details>
<summary>Tab View Template</summary>

---
The _Tab View_ template creates a basic custom analysis with a very basic display. It allows selecting from a small number of elements to display your analysis data, and each element is displayed in a separate tab. It has a property grid to customize analysis parameters and a run button that is used to trigger the analysis. The advantages of using this template is that it provides the simplest way of getting started on creating extensions, as it does not required extra code to define the user interface. The downside is that it is much more restrictive regarding how it can be customized.

For more complex requirements for displaying data, a _Standard_ analysis is more appropriate. However, the standard template will require more code and will expect use of [XAML](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/xaml/?view=netdesktop-6.0) for defining the analysis user interface.

---
</details>

Enter a name for your project and choose a location on your local computer to store your source code files. It will be generally good practice to follow [.NET Naming Conventions](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/naming-guidelines). I suggest capitalized words with no spaces. Periods can be used to represent things such as organization or higher level projects. (e.g. Cameca.Extensions.Templates)
We will simply call this example extension "IonCountAnalysis"
|:warning: WARNING |
|:-----------------|
|Ensure that the _Place solution and project in the same directory_ option is **checked**. The template will manage the creation of both the project and solution files, and this options must be enabled for the template to create the project properly.|

Click _Next_ to advance to the _Additional information_ screen.
Enter additional information and select custom template options.

|:warning: WARNING |
|:-----------------|
|The Authors and Description field are **required** to use the recommended NuGet packaging for distributing your extension. Due to template limitations, the fields cannot be enforced to be required on this screen, but ensure that they are populated with some value.|

Enter your name under Authors, and enter a brief description such as "An analysis to display the current ion counts". Display name will be used by the template to set the extension display information. This will be what is displayed in the analysis tree menu when creating an instance of this analysis and on headers for analysis displays. If no information is entered, the project name will be used. We will enter "Ion Counts".

The checkboxes below add additional optional components to the project. To keep our first extension simple, we will leave all of these unchecked.

Click create and the template will create your extension project.

### Test out the extension
The templates are designed such that they can be compiled and run in AP Suite out of the box. Lets try it now. Select Build -> Build Solution. The template is configured so that when built in the default _Debug_ configuration, the output files are placed in the default location that AP Suite looks for extensions. Now select Debug -> Start Debugging and AP Suite will launch, and it will load the extension on startup.
<details>
<summary>More Information</summary>

---
These instructions assume that AP Suite has been installed per CAMECA recommended instructions and has all default options.

The default location that AP Suite looks for extension is "%LOCALAPPDATA%\CAMECA\AP Suite\Extensions". When Visual Studio builds your extension project, it is configured to place the output files directly in this location. Double click on the Project in the Solution Explorer panel to open up the *.csproj configuration file. You can see the line `<OutputPath>$(LOCALAPPDATA)\CAMECA\AP Suite\Extensions\$(AssemblyName)</OutputPath>` that controls this.

The template includes a Properties/launchSettings.json file that defines what is launched with the extension is run. See Debug -> {Project Name} Debug Properties. The first options should be _Launch AP Suite_ and it starts the AP Suite executable assuming it was installed in the default per-user location. If your AP Suite was installed per-machine or the location was changed during installation, the path will need to be updated here.

---
</details>

Open up an analysis of your choice. Right click on the Top-Level Node or on and ROI, and from the _Custom Analysis_ submenu you should now see your "Ion Count" analysis. Select and create an instance of this analysis. Enter a name and click OK. You should have a mostly empty screen with a run button in the upper left corner and an empty properties view below.

### Implementation
Close AP Suite and return to Visual Studio. Now that we know the extension runs, let's implement a very simply analysis.

In the Solution Explorer panel, you should have a IonCountAnalysisAnalysis.cs (you may not want to name your projects with an "Analysis" suffix, or perhaps change the name of this file).

There is an empty Run method that we need to fill in. In this simplified template, there are three input parameters. IIonData is the main source of information about the currently selected ions (either all information, or limited if the analysis is applied to an interface subgroup or ROI). The options class is another file that you can use to expose parameters to control the analysis when running in AP Suite. We will not be using it for this example. Finally, the IViewBuilder is the special parameter for the Tab View template that provides a method of creating simply displays without more complicated user interface definition markup.

We'll first make a simply class to represent rows in our table.
```csharp
public class IonCountRow
{
    public string Name { get; }
    public ulong Count { get; }

    public IonCountRow(string name, ulong count)
    {
        Name = name;
        Count = count;
    }
}
```

Then update the run method with the following code.
```csharp
public void Run(IIonData ionData, IonCountAnalysisOptions options, IViewBuilder viewBuilder)
{
    var ionCountRows = new List<IonCountRow>();
    foreach (var (ionTypInfo, count) in ionData.GetIonTypeCounts())
    {
        var row = new IonCountRow(ionTypInfo.Name, count);
        ionCountRows.Add(row);
    }
    viewBuilder.AddTable("Ion Counts", ionCountRows);
}
```
We create a list for the rows. Then we ask `ionData` for the ion types and counts.
Iterating through this dictionary, we'll create new row objects for display and add them to our list.

Finally, we tell the `viewBuilder` to add a new table. The title should be "Ion Counts", and we provide it with a collection where each item will be a row. The properties of this item define the columns in the table.

### Finished
Build the project again. New output files will replace the old copies in the extension directory. Start the debugger again as before to launch AP Suite.
Open an analysis tree and add the custom analysis once more. This time, when you click "Run" you should see a table added to the main blanks screen with a column for Name and for Count. As a bonus, try setting a breakpoint back in Visual Studio in the Run method by selecting a line and using Debug -> Toggle Breakpoint or pressing F9. Now try clicking the Run button in AP Suite again. The program will now be paused on the line you selected and you can use the powerful Visual Studio debugger tools to inspect current variables and more. Getting familiar with using the debugger will make development of extension substantially easier.

Congratulations, you have created your first AP Suite extension! This barely scratches the surface of what can be accomplished with this new extension infrastructure. Consider exploring the other templates, browsing through other repositories on the organization GitHub, and familiarizing yourself with information in this wiki as it is added. We can't wait to see what tools and functionality you will create!