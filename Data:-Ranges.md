Range data is accessible through the IMassSpectrumRangeManager service.

### Setup
Request injection of the IMassSpectrumRangeManagerProvider in the constructor of the extension Node class.

```csharp
class CustomAnalysisNode : StandardAnalysisNodeBase
{
    private readonly IMassSpectrumRangeManagerProvider massSpectrumRangeManagerProvider;

    public CustomAnalysisNode(IStandardAnalysisNodeBaseServices services, IMassSpectrumRangeManagerProvider massSpectrumRangeManagerProvider)
        : base(services)
    {
        this.massSpectrumRangeManagerProvider = massSpectrumRangeManagerProvider;
    }
}
```
Resolve the manager instance using the node InstanceId, then call either GetIonRanges or SetIonRanges.
```csharp
async Task ExampleUseRanges()
{
    var manager = massSpectrumRangeManagerProvider.Resolve(InstanceId);
    // Get existing ranges
    var ranges = manager.GetRanges().ToList();
    // Add a new ion/range
    var newRanges = ranges.Add(new IonTypeInfoRange(
        "Fe",
        new IonFormula(new [] { IonFormula.Component("Fe", 1) }),
        7.09,
        55.5,
        56.6,
        Colors.Red
    ));
    // Set new ranges
    await manager.SetIonRanges(newRanges);
}
```

Each IonTypeInfoRange instance returned from GetIonRanges or passed to SetIonRanges represents a single unique range, _not_ a unique ion. This an analogous to individual lines in a classic RRNG file. Each ion is keyed by IonTypeInfoRange.Name, so to get all ranges for a specific ion, group by Name. When setting ions, always ensure all previous ranges are included if adding ranges: the ranges are always entirely overwritten by the given new ranges. The set methods will throw if there is more than one IonTypeInfoRange instance with matching names but different Formula or Volume property values. Always ensure that all Formula and Volume values match for all IonTypeInfoRange instances of the same name.

Use SetIonRangesSync to set ranges synchronously. This works the same as SetIonRanges but will not show any indicator during setting the range in AP Suite. However, it is sometimes easier to use the synchronous version than convert an async method or for interoperability with other languages that do not support C# async such as Python.