This guide will walk you through getting started creating your first custom analysis for CAMECA AP Suite. By the end of this guide, you should have a functional extension that can be loaded into AP Suite. To keep it very simple, we will be implementing a simple ion count analysis that will display a table containing the outputs of each ions.

### Required software setup
1. Ensure that either AP Suite 6.3.0+ or IVAS 6.3.0+ are installed and licensed. See [www.atomprobe.com](https://www.atomprobe.com/keyaptlinks/apsuite6) for download or contact CAMECA for more assistance if necessary.
2. Ensure that Visual Studio 2022 is installed.  Download at [visualstudio.microsoft.com](https://visualstudio.microsoft.com/vs/community/). Community edition is free and sufficient for extension development. During installation, ensure that the ".NET desktop development" workload is installed.

### Install templates
CAMECA has publish a few templates to help users quickly get started developing AP Suite extensions. To install the template package, open a command terminal (PowerShell or Command Prompt) and run the following. `dotnet new --install Cameca.Extensions.Templates --nuget-source https://www.myget.org/F/cameca-extensions-dev/api/v3/index.json`.
<details>
<summary>More Details</summary>

The [dotnet new](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-new) is the .NET CLI templating system. This command installs additional templates for future use from the CAMECA Extension Templates package that is hosted in a NuGet feed on myget.org.

You should see the following line as part of the output: `Success: Cameca.Extensions.Templates installed the following templates:`

At this point, you can additionally run `dotnet new list` to see all available templates.
</details>