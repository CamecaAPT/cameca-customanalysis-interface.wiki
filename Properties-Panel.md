# Properties Panel
The properties panel allows for streamlined access to simple user input.
## General Usage
Generally, there are three main parts to creating an entry in the property panel. 
1. The private field variable. `private int ionCount;` This can also be given an initialized value to present a default value to the user and program. Such as: `private int ionCount = 10;`
2. The Display attribute tag. `[Display(Name = "Ion Count")]` See below for attribute tags
3. The public property variable. 
```cs
public int IonCount
{
    get => ionCount;
    set => SetProperty(ref ionCount, value);
}
```
All together, it can look something like this:
```cs
private int ionCount;
[Display(Name = "Ion Count")]
public int IonCount
{
    get => ionCount;
    set => SetProperty(ref ionCount, value);
}
```
## Attributes
By using a `[Display()]` Attribute tag, you can customize some settings of your custom property. A list of supported types are below:
* `AutoGenerateField = bool` Whether or not to show the given property. Visible if true, not visible if false. Defaults to visible (true)
* `AutoGenerateFilter = bool` 
* `Description = string` Tooltip displayed when hovering over the given property in the properties panel
* `GroupName = string` 
* `Name = string` The name of the property that shows up on the left side of the properties panel for identification. If not specified, will be same as variable name
* `Order = int` Order in which the options appear. Smaller numbers appear on top, and larger numbers appear on the bottom
* `Prompt = string` 
* `ResourceType = System.Type`
* `ShortName = string`
## Additional Features
* **Saving and Loading:** Public [Properties](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/properties) will automatically be saved and restored with the analysis tree
* **Default Values:** By initializing the variable beforehand, you can give a default value to the user and program