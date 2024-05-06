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