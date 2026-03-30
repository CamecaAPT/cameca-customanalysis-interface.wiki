# Display Info
The [INodeDisplayInfo](https://github.com/CamecaAPT/cameca-customanalysis-interface/blob/main/Cameca.CustomAnalysis.Interface/INodeDisplayInfo.cs) defines a source of a Title and Icon. This is used both at extension registration to provide the title and optional icon in the Analysis tree, and also in the menu registration to provide the name and icon in the generated extension context menu. In nearly all cases both of these will be the same value, so the recommended pattern is to create one singleton instance (typically alongside the main Node for the extension) and reference it in both extension registration and in menu registration. This is the approach the CAMECA provided templates take. Look for a DisplayInfo property on the custom analysis Node instance. By default, the templates only set the Title property as provided in the template initialization.

```csharp
public class NodeDisplayInfo : INodeDisplayInfo
{
    public string Title { get; } = "Example Title";
}
```

## Icons
The interface requires an [ImageSource](https://learn.microsoft.com/en-us/dotnet/api/system.windows.media.imagesource?view=windowsdesktop-10.0) for the Icon. The recommended pattern is to add your icon image (.jpeg, .png, etc) to the solution. For organization, it is recommended to create an Images folder for these resources. Right click on the image file and select Properties to show the `Properties` panel. Under `Build Action`, select `Resource` to include the image as a resource in the build output. Then add some code to load each resource and create a static `ImageSource` instance from each source resource file. Consider using the code snippet below to create `ImageSource` instances and reference them in the `IDisplayInfo` implementation.

This code assumes the image resources are under an "Images" directory, but feel free to modify the code as necessary to point to the correct location. Update the name of the resource file name and the static property name with your own icon name.

```csharp
using System;
using System.Reflection;
using System.Windows.Media;
using System.Windows.Media.Imaging;

internal static class ImageContainer
{
    /// <summary>
    /// Create a static ImageSource for each image resource.
    /// </summary>
    public static ImageSource AnalysisIcon { get; } = CreateAndCheckUriString("AnalysisIcon.png");

    /// <summary>
    /// Get an ImageSource from URI string
    /// </summary>
    /// <param name="imageName">Image filename</param>
    /// <param name="folderName">Path to images in assembly</param>
    /// <returns></returns>
    private static ImageSource CreateAndCheckUriString(string imageName, string folderName = "Images")
    {
        string path = $"/{folderName}/{imageName}";
        Uri uri = GetResourceUri(Assembly.GetCallingAssembly(), path);
        var image = new BitmapImage(uri);
        image.Freeze();
        return image;
    }

    private static Uri GetResourceUri(Assembly assembly, string path)
    {
        return new Uri($"pack://application:,,,/{assembly.GetName().Name};component/{path}");
    }
}
```

This static loader utility then can be used as follows

```csharp
public class NodeDisplayInfo : INodeDisplayInfo
{
    public string Title { get; } = "Example Title";
    public ImageSource? Icon { get; } = ImageContainer.AnalysisIcon;
}
```

Assuming the use of the CAMECA templates, this should be sufficient, as the `NodeDisplayInfo` instance in the custom analysis Node template is used in both the default extension and menu registration code.

