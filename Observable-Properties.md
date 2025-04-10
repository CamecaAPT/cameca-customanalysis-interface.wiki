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