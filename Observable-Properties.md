# Structure
Code and logic is located in a C# ViewModel class, and the visual elements and layout are defined in a XAML View class. The connection between the two is made using property `Binding` in the XAML markup to link to a property defined in the ViewModel.

```mermaid
flowchart LR
    A[View] <-..->|Binding| B[ViewModel]
```

```csharp
class ViewModel
{
  // Simplification to illustrate structure, do not use as is
  public string ButtonName { get; }
  public ICommand ButtonCommand { get; }
}
```

```xaml
<Button Content={Binding ButtonName} Command={Binding ButtonCommand} />
```

# Observability
For the View to notify the ViewModel of changes (such as typing into editors), and for the ViewModel to update the View when data changes, the bound properties must be made "observable". At a technical level, the WPF framework accomplishes this using "change" events that are defined in a few standard interfaces.

## [INotifyPropertyChanged Interface](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanged?view=net-6.0)
The INotifyPropertyChanged interface defines a `PropertyChanged` event. This is the most common method of notification of changes between the View and ViewModel. The ViewModel should always implement this interface. (In the AP Suite extension infrastructure, the base classes implement this interface for you).

## [INotifyCollectionChanged Interface](https://learn.microsoft.com/en-us/dotnet/api/system.collections.specialized.inotifycollectionchanged?view=net-6.0)
The INotifyCollectionChanged interface defines a `CollectionChanged` event. This is used to perform partial updates to collections. While it can be possible to define a basic List property in the ViewModel and fire the `INotifyPropertyChanged.PropertyChanged` event when the list is changed, this applies to the List as a whole. To WPF, this will indicate that the entire list has been changed, and everything associated with that list will be re-rendered. If the property is instead a collection that implements `INotifyCollectionChanged`, the `CollectionChanged` event can notify WPF of exactly what change was made, so only the changed items in question need to be re-rendered. In practice, in nearly always is sufficient to simply use [`ObservableCollection<T>`](https://learn.microsoft.com/en-us/dotnet/api/system.collections.objectmodel.observablecollection-1?view=net-6.0) in places where one would otherwise expose a public `List<T>` or `T[]` array property. This can be used in the same way as the more standard collections, except that methods such as `.Clear`, `.Add`, or `.Remove` will automatically fire the `INotifyCollectionChanged.CollectionChanged` event to notify the View of what specific item has changed.

For example, if creating a `Table` control with many rows, it would be possible to bind to a basic `List<T>`. If a row is added, it would be possible to manaually first the ViewModel `INotifyPropertyChanged.PropertyChanged` event to notify the `Table` that the content has changed. Then WPF would replace and re-render the _entire_ table.

If instead an `ObservableCollection<T>` is used, when the same code adds a row, instead of the entire property being marked as changed, instead the `INotifyCollectionChanged.CollectionChanged` fired by the `ObservableCollection<T>` will notify WPF that only the specific row was added, and a re-render will apply to _only_ the added table row, leaving the rest of the table untouched.

As general rule of thumb, any time a public property in the ViewModel is a collection, and is being used to populate a control in the View that accepts a collection (e.g. Table, ListView, etc), then an ObservableCollection<T> should be used.

Note than in the AP Suite extension infrastructure, the provided charting controls all accept collections. The charts generally allow rendering multiple plots or datasets in the same charts (multiple lines, different point clouds, interactive controls, etc). To manage this efficiently, chart bindings should nearly always be bound to `ObservableCollection<IRenderData>` properties. Adding `IRenderData` instances to this collection will render them in the chart without having to touch other parts of the displayed chart data. Likewise, use `.Clear()` to clear the chart of all displayed data.\

## [ICommand Interface](https://learn.microsoft.com/en-us/dotnet/api/system.windows.input.icommand?view=net-6.0)
INotifyPropetyChanged and INotifyCollectionChanged both are designed to support "two-way binding". The change events notify the ViewModel if the View changes (e.g. a user types into a text box) and notify the View if the ViewModel changes (e.g. the chart data is programmatically changed). These both work well for persistent state that is displayed in the view.

The ICommand interface is used for triggered actions from the View that are not related to specific state. The most basic example is a Button control. When the button is clicked, the ViewModel needs to be aware of the one-time "command" action.

This is accomplished with public properties in the ViewModel that implement the ICommand inteface. The ViewModel exposes a public property implementing ICommand, and a control in the View binds to that command property. When the View triggers the command, the associated code is executed in the ViewModel.

In practice, this is usually accomplished with instance of a class such as [RelayCommand](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/mvvm/relaycommand) in a supporting dependency such as MVVM Toolkit that implements the ICommand interface. This dependency is included by default with other AP Suite extension dependencies. The RelayCommand is created with a reference to a specific method, and when the command is executed, the associated function is run.

```csharp
public ViewModel
{
  public RelayCommand ButtonActionCommand { get; }

  public ViewModel()
  {
    ButtonActionCommand = new RelayCommand(ButtonAction);
  }

  private void ButtonAction()
  {
    // This method is called when the ButtonActionCommand property is executed
  }
}
```

```xaml
<Button Content="Call ButtonAction" Command={Binding ButtonActionCommand} />
```

# Simplifying Observability
## Base Manual Implementation
It is possible to implement all these interfaces and wire up event notifications manually. However, to do so correctly can get quite verbose for even a single observable property. Take for example a public string property called `Name` that we want to bind to a `TextBox` in the view to type a name into. To make this observable completely manually, we can do the following.

```csharp
public class ViewModel : INotifyPropertyChanged
{
    // Backing variable to store the Name property value
    private string? name = null;

    // Public property that implements "observablility"
    public string? Name
    {
        // get returns the current value of the backing field
        get => name;
        // set calls SetProperty with a reference to the backing field, the new value for comparison and update of backing field, and the name of the public property for the PropertyChanged event
        set => SetProperty(ref name, value, nameof(Name));
    }

    // The PropertyChanged event required by the INotifyPropertyChanged interface
    public event PropertyChangedEventHandler? PropertyChanged;

    // Helper method to invoke the PropertyChanged event if a property value has been changed
    private bool SetProperty<T>(ref T field, T newValue, string? propertyName = null)
    {
        // Use the default equality comperer to check if the new value differs from the existing value
        if (EqualityComparer<T>.Default.Equals(field, newValue))
        {
            // If the new value is the same, do not fire the PropertyChanged event
            return false;
        }

        // Update the backing field passed to this method by reference
        field = newValue;

        // Fire the PropertyChanged event with the property name of the property that has been changed
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));

        return true;
    }
}
```

```xaml
<TextBox Text={Binding Name} />
```

## Simplifying Observability with MVVM Toolkit ObservableObject
This can clearly get quite verbose to set up for each ViewModel and bound public property, especially if there are multiple different views in the application. To simplify the code, libraries such as the included MVVM Toolkit provide base classes and other tooling to simplify the setup. The most basic is [ObservableObject](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/mvvm/observableobject). This base class implements the `INotifyPropertyChanged` interface to eliminate additional setup in each class.

The example above can be simplified using this base class.
```csharp
public class ViewModel : ObservableObject
{
    // Backing variable to store the Name property value
    private string? name = null;

    // Public property that implements "observablility"
    public string? Name
    {
        // get returns the current value of the backing field
        get => name;
        // set calls SetProperty with a reference to the backing field, the new value for comparison and update of backing field, and the name of the public property for the PropertyChanged event
        // Note that the SetProperty implementation in ObservableObject includes [CallerMemberName] for the SetProperty propertyName paramter, so if not provided, the name of the calling property will be set
        // This means that we don't need to manually pass nameof(Name), instead leaving this optional paramter blank will automatically use the correct name of the property.
        set => SetProperty(ref name, value);
    }
}
```

This dramatically simplifies implementing observable properties. This is a common and acceptable way of implementing the ViewModel properties.

## Minimal code using MVVM Toolkit source generators
While the simple implementation with the base class can be sufficient, even this approach includes additional boilerplate code and duplication. With multiple observable properties, this approach that required explicit backing fields and a SetProperty setter implementation for each property can still become more verbose than necessary. Notably, the public property will always take the same form.
```csharp
private object backingField;

// This will always have the same structure, only the name and datatype will change, both of which can be identified by looking at the backing field.
public object BackingField
{
    get => backingField;
    set => SetProperty(ref backingField, value);
}
```

Recognizing this, [C# source generators](https://devblogs.microsoft.com/dotnet/introducing-c-source-generators/) can be leverages to simplify this code even further. MVVM Toolkit provides [source generators](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/mvvm/generators/overview) that can be used to simplify ViewModel implementations. This can be used to implement observable properties by only defining the private backing field and applying the [ObservableProperty] attribute which will automatically generate the public property implementation using the information of the field type and name as noted above. The [RelayCommand] attribute applied to methods can also be used to automatically generate the public Command property necessary for binding the view. Note that to use these attributes, the class must both derive from ObservableObject and be made partial with the [`partial`](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/partial-classes-and-methods) keyword.

An example to demonstrate how this can simply a complex ViewModel
```csharp
public class ViewModel : ObservableObject
{
    private string? parameter1 = null;
    public string? Parameter1
    {
        get => parameter1;
        set => SetProperty(ref parameter1, value);
    }

    private bool parameter2 = false;
    public bool Parameter2
    {
        get => parameter2;
        set => SetProperty(ref parameter2, value);
    }

    private double parameter3 = 0d;
    public double Parameter3
    {
        get => parameter3;
        set => SetProperty(ref parameter3, value);
    }

    public RelayCommand VaidateParametersCommand { get; }

    public ViewModel()
    {
        VaidateParametersCommand = new RelayCommand(VaidateParameters);
    }

    private void ValidateParameters()
    {
        // Validate the parameters
    }
}
```

```xaml
<TextBox Text="{Binding Parameter1}" />
<CheckBox IsChecked="{Binding Parameter2}" />
<TextBox Text="{Binding Parameter3}" />

<Button Content="Validate" Command="{Binding ValidateParametersCommand}" />
```

The above code can be simplified using source generators. The following is equivalent to the code above
```csharp
public partial class ViewModel : ObservableObject
{
    [ObservableProperty]
    private string? parameter1 = null;

    [ObservableProperty]
    private bool parameter2 = false;

    [ObservableProperty]
    private double parameter3 = 0d;

    [RelayCommand]
    private void ValidateParameters()
    {
        // Validate the parameters
    }
}
```

```xaml
<TextBox Text="{Binding Parameter1}" />
<CheckBox IsChecked="{Binding Parameter2}" />
<TextBox Text="{Binding Parameter3}" />

<Button Content="Validate" Command="{Binding ValidateParametersCommand}" />
```

The public properties with the upper-case names are generated, and a public RelayCommand is generated for the associated method with a "Command" suffix applied to the method name.

While this source generation can come with some trade-offs (some may find the lack of generated code in the same file and the concept of partial classes entirely confusing or unnecessarily unclear), the resulting ViewModel code reduces extra code and duplication, potentially making it easier to see multiple observable properties at a glance, avoid mistakes in linking properties to the correct backing fields that can cause confusion when properties then don't appear to update correctly, simplify refactoring code, and generally allow for a focus on logic rather than writing framework code. For these reasons, the AP Suite extensions template utilize these source generators by default.

If a developer finds this confusing and prefers to explicitly write the observability code, they are able to do so by removing these generator attribute and implementing the necessary code themselves as indicated in the sections above.