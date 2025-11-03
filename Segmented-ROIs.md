## Use
Cameca.CustomAnalysis.Utilities v5 adds support for automatically creating and managing child segmented ROI nodes based on the parent node data section. If a custom analysis can write a unique value for each ion in the dataset as a byte, then an instance of SegmentedRoiManager can be used to automatically create multiple child ROIs, where each child filters the dataset to one of all the possible unique values. This is useful for custom analyses that partition the dataset into phases or other disjoint regions.

// In the IModule implementation
```diff
class Module : IModule
{
  public void RegisterTypes(IContainerRegistry containerRegistry)
  {
+    containerRegistry.RegisterSegmentedRoi();
  }
}
```

// In a node that is marked as NodeType.DataType (such as BasicCustomAnalysisBase)
```diff
internal partial class Analysis : BasicCustomAnalysisBase<Properties>
{
  // Note this should match the service type of the base class: For BasicCustomAnalysisBase this should be IStandardAnalysisFilterNodeBaseServices
+ private readonly SegmentedRoiManager<IStandardAnalysisFilterNodeBaseServices> segmentedManager;

  public Analysis(IStandardAnalysisFilterNodeBaseServices services, ResourceFactory resourceFactory,) : base(services, resourceFactory)
  {
+   segmentedManager = SegmentedRoiManager.Create(this);
  }

  // As a data node, by default, no ions are passed through the custom analysis.
  // To have child data nodes, all data must be passed through the parent to be accessible for the children to filter
  // Use the AllowAllFilter helper to pass through all ions
  protected override async IAsyncEnumerable<ReadOnlyMemory<ulong>> GetIndicesDelegateAsync(IIonData ionData, IProgress<double>? progress, [EnumeratorCancellation] CancellationToken cancellationToken)
  {
+   foreach (var chunk in ionData.AllowAllFilter(progress, cancellationToken))
+   {
+     yield return chunk;
+   }
  }

  // Generally in the update method, after ensure the data section is written/updated, call the SegmentRoiManager.Update function to update the child ROIs
   protected override async Task<bool> Update(CancellationToken cancellationToken)
   {
+    // Ensure that a 1-1 data section of bytes where each ion byte represents a child segment assignment is created at this point
+    segmentedManager.UpdateSync(cancellationToken: cancellationToken);
     return true;
   }
}
```

### Update parameters
The Update methods have two parameters that can configure/control the child nodes. The first is a delegated function that creates the title for each child node. It should accept a byte value (the value for that ROI) and return a string. This allows created a delegate function that can label each child node, or create a custom template name. If no delegated title function is passed, or if a null value is returned for any value, those children will be labeled with "Segment {value}"
The second parameter accepts a collection of values for which no children should be created. This is useful if the ion assignments are not comprehensive. Ions for which no useful region is assigned can be assigned some fixed value (e.g. 0 or 255), and then that value can be passed here to avoid creating a child ROI for it.