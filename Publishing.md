# GitHub Actions
**Goal**: I want to publicly share my extension source code and make it easy for others to download and install the extension
This approach assumes that GitHub will be used to share your extension source code, compile the extension using GitHub Actions, and provide a method of downloading recently compiled versions via GitHub Releases.
Each AP Suite Extension Template includes an optional feature to generate a configuration file to set up this process. When creating an extension, check the "Add GitHub Actions" option. It is highly recommended to also add a README and LICENSE file when publicly publishing your code.
<img width="667" alt="image" src="https://github.com/user-attachments/assets/58c0e355-b0ff-4854-843f-fb17c990baf3">
Using a GitHub account, create a new repository and use Git to push your changes to this repository. When ready to publish, from your GitHub repository main code page, click "Releases", then click "Draft a new release". Under "Choose a tag", type in a required version for the release. This should take the form of "v{number}.{number}.{number}" (ex. "v1.0.0", "v2.5.2"). Add Release title and description if desired, then "Publish release".

At this point, your current code will be tagged with the specified version name. This will trigger the configured GitHub Actions added to the template to have GitHub compile your extension. The status can be monitored from the "Actions" tab in GitHub.

When completed, there should be an entry in the GitHub Releases page. For the given release, under "Assets", there should be a *.nupkg file available for download. A link to this file can be shared for others to download and install into their instance of AP Suite. If this file is not available, other users can additionally always download the source code and build this package manually to install if necessary. See *Build Package Locally* section instructions below.

# Installing a *.nupkg Extension
In AP Suite, open *Configuration* > *Extensions*. Click the following icon next to the search bar. 
![image](https://github.com/user-attachments/assets/1230249b-b771-46dc-85d6-ebc4f3fd4577)
On your computer, browse to the *.nupkg file to install. Restart AP Suite to trigger the Extension Installer application to apply the changes.

# Build Package Locally
Open the extension for development in Visual Studio, from the "Solution Explorer" panel, right click the top-level solution and select "Open in Terminal". In the opened terminal panel ("Developer PowerShell" by default), enter the following command to build and package your extension into a *.nupkg file. Enter the desired version ("{number}.{number}.{number}") and a path to where the output files should be saved where indicated.
`dotnet pack --configuration Release --property:Version={version} --property:PackageOutputPath={output_location}`
When finished, navigate to output location to find the compiled *.nupkg extension file. Install this file in AP Suite as indicated above.

## With C++ Project
If your extension includes a reference to a local C++ project, the above instructions will not work, as the `dotnet` command line tool can not be used to build a C++ project. Instead, the build and pack steps must be performed separately with the correct tools.

From Windows start menu, open "Developer Command Prompt for VS 2022". This terminal is configured with paths to the correct build tools such as MsBuild.exe. In the command prompt, navigate to the directory of your extension solution. The following command can then be run to build a solution that includes a C++ project, then upon success packages the extension project into a NuGet package. Note that the *.csproj file of your extension should now be explicitly referenced (and is usually in a subdirectory, so `{csproj_file}` should usually look something like `".\ExtensionName\ExtensionName.csproj"`. It is also important to specify `{version}` twice to be included in each command. The first inclusion in the build command encodes the version into the compiled DLL itself, while the second reference includes the version in the NuGet package metadata and filename.

`msbuild /t:Build /p:Configuration=Release /p:Platform=x64 /p:Version={version} && dotnet pack "{csproj_file}" --no-build /p:Version={version} /p:Platform=x64 /p:IncludeSymbols=False --output "{output_location}"`