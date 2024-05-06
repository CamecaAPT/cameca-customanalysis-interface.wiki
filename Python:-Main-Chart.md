Python extensions can create point clouds or triangle mesh surfaces to be displayed in the main 3D chart. This requires AP Suite 6.3.3+ and referencing Cameca.CustomAnalysis.PythonCore v1.1.0 or higher.

## Example
If using the [Python extension template](https://github.com/CamecaAPT/cameca-customanalysis-interface/wiki/Python#create-the-extension), there will be a Python file with a main function entry point. This example can be placed in this file to demonstrate creating point clouds and a single triangle surface mesh.

```python
import typing
import numpy as np
import pyapsuite

def main(context: pyapsuite.APSuiteContext) -> typing.Optional[typing.Iterable[int]]:
	positions = context.sections["Position"].data
	ion_types = context.sections["Ion Type"].data

	# Example: Point Cloud
	# Identity the ion type id for Cu by looking up the index in the ions list
	cu_id = [i.name for i in context.ions].index('Cu')
	# Create a boolean mask where all Cu ions are True
	cu_mask = (ion_types == cu_id).flatten()
	# Use mask to filter positions to only Cu positions
	cu_positions = positions[cu_mask ]

	# Create Points chart object at the Cu positions. Color and visiblity state can also be set
	cu_points = pyapsuite.Points(cu_positions, color=[1, 1, 1, 1])

	# Add the point cloud to the chart by giving it a unique name and adding to the chart property of the APSuiteContext
	context.chart["Cu"] = cu_points
	
	# Retrieve the object to read or change values
	print(f"Cu is visible: {context.chart['Cu'].visible}")
	
	# Example 2: Triangle mesh surface (single triangle)
	# Surfaces can be created by defining an indexed triangle array.
	# vertices are 3D points of the same time as the Points positions
	# indices should be a list of indices into the array of vertices. Each three values index counter-clockwise into the list of vertices to define triangle of the surface.
	# indices array is flat, but should consist of triples, therefore the length should be a multiple of 3
	vertices = np.array([[10, 0, 10], [0, 0, -10], [-10, 0, 10]], dtype=np.float32)
	indices = np.array([0, 1, 2], dtype=np.int32)
	# Make the surface mostly transparent by setting the alpha channel to 30%
	transp_red = [1, 0, 0, 0.3]
	# Create and add the surface mesh
	context.chart["Triangle"] = pyapsuite.Surface(vertices, indices, color=transp_red)
	return None
```

## Controlling Visibility
It may be desirable to support toggling visibility of the added objects in the main display from the Analysis Tree in AP Suite, similar to the functionality of Ion Types and ROIs. Unfortunately this can not be done from the single main Python file entry point due to the event based architecture. Additionally, while there is general extension support for adding this checkbox, there is currently no method for accessing this value through the Python extension library. As this can cause the visibility state to become out of sync, it is not included by default in the standard Python extension. By default, a Python extension manipulating the main 3D chart should manage object visibility itself.

If the visibility toggle behavior is desired, copy the following code into the Python template extension project to add this support. This will do the following: when the checkbox is checked to enabled, all added chart objects will be set to visible. When checked to disabled, all chart object will be set to not visible. The state of the checkbox will not be considered when adding new objects to the chart.

1. Open the Python template extension in Visual Studio.
2. Create a new class named `ToggleMainChartVisiblityService.cs` in the `\Core` folder.
3. Paste the following code into the `ToggleMainChartVisiblityService.cs` file, overwriting all other content.
```csharp
using Cameca.CustomAnalysis.Interface;
using System.ComponentModel;
using Prism.Events;
using System;

namespace PythonAnalysis1.Core;

internal class ToggleMainChartVisiblityService
{
    private readonly IIdProvider idProvider;
    private readonly IEventAggregator eventAggregator;
    private readonly INodeVisibilityControlProvider nodeVisibilityControlProvider;
    private readonly IMainChartProvider mainChartProvider;
    private bool initialized = false;
    private Guid? instanceId;

    public ToggleMainChartVisiblityService(IIdProvider idProvider, IEventAggregator eventAggregator, INodeVisibilityControlProvider nodeVisibilityControlProvider, IMainChartProvider mainChartProvider)
    {
        this.idProvider = idProvider;
        this.eventAggregator = eventAggregator;
        this.nodeVisibilityControlProvider = nodeVisibilityControlProvider;
        this.mainChartProvider = mainChartProvider;
    }

    private void OnVisibilityCheckboxChange(IChart3D chart, bool isChecked)
    {
        // This function can be modified as necessary to control visibility
        // This simply attempts to toggle the visible state of all rendered items in the main chart on or off
        foreach (var renderData in chart.DataSource)
        {
            renderData.IsVisible = isChecked;
        }
    }

    public void Register(object instance)
    {
        this.instanceId = idProvider.Get(instance);
        eventAggregator.SubscribeNodeAdded((NodeAddedEventArgs args) => {
            if (nodeVisibilityControlProvider.Resolve(args.NodeId) is { } nodeVisibilityControl)
            {
                nodeVisibilityControl.IsEnabled = true;
                nodeVisibilityControl.IsVisible = true;
                nodeVisibilityControl.PropertyChanged += NodeVisibilityControl_PropertyChanged;
            }
            initialized = true;
        }, (NodeAddedEventArgs args) => args.NodeId == instanceId.Value && !initialized);
    }

    private void NodeVisibilityControl_PropertyChanged(object? sender, PropertyChangedEventArgs e)
    {
        if (instanceId.HasValue
            && e.PropertyName == nameof(INodeVisibilityControl.IsVisible)
            && sender is INodeVisibilityControl nodeVisibilityControl
            && mainChartProvider.Resolve(instanceId.Value) is { } mainChart)
        {
            OnVisibilityCheckboxChange(mainChart, nodeVisibilityControl.IsVisible);
        }
    }
}
```
4. Open the file ending with `*Module.cs` and locate the `RegisterTypes` function. Add the following line.
```diff
public void RegisterTypes(IContainerRegistry containerRegistry)
{
  // Keep other content of this function, just add this one line somewhere in the function body
+  containerRegistry.Register<ToggleMainChartVisiblityService>();
}
```
5. Open the file ending with `*Node.cs` and locate the class constructor. Modify the constructor signature by adding a `ToggleMainChartVisiblityService toggleMainChartVisiblityService` parameter, then add a `toggleMainChartVisiblityService.Register(this)` registration line.
```diff
-public PythonAnalysis1Node(IPyExecutor pyExecutor /* other services */) : base(services)
+public PythonAnalysis1Node(ToggleMainChartVisiblityService toggleMainChartVisiblityService, IPyExecutor pyExecutor /* other services */) : base(services)
{
+  toggleMainChartVisiblityService.Register(this);
  // Keep other code in the constructor
}
```

After following these instructions, the Python extension will now have a checkbox that will toggle the visibility of any objects added to the main 3D chart from the Python extension.