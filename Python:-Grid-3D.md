Python extensions can access Grid 3D data as calculated by the default Grid 3D entry in the AP Suite analysis tree. This returns a three dimensional array of values for each defined ion type, where each value is a delocalized count of the specified ion in the corresponding grid voxel. This requires AP Suite 6.3.3+ and referencing Cameca.CustomAnalysis.PythonCore v1.2.0 or higher.

Data can be accessed with `context.grid3d`. If the Grid 3D node is deleted from the analysis tree, then the value returned will be `None`.

## Example
If using the [Python extension template](https://github.com/CamecaAPT/cameca-customanalysis-interface/wiki/Python#create-the-extension), there will be a Python file with a main function entry point. The following example prints data accessible through grid3d object, and displays spheres at grid center-points where Cu counts > 5.

```python
import typing
import numpy as np
import pyapsuite

def main(context: pyapsuite.APSuiteContext) -> typing.Optional[typing.Iterable[int]]:
	# Examples of available Grid 3D data
	print(context.grid3d.voxel_size)
	print(context.grid3d.delocalization)
	print(context.grid3d.erode_by_delocalization)
	print(context.grid3d.do_first_pass_deloc)
	print(context.grid3d.num_voxels)
	print(context.grid3d.voxel_size)
	print(context.grid3d.grid_delta)
	print(context.grid3d.grid_range)
	
	# Create an array of grid center point positions
	grid_pos = grid_centers(context.grid3d)

	# Get voxel values for Cu
	cu_id = [i.name for i in context.ions].index('Cu')
	grid_values = context.grid3d.get_for_ion_index(cu_id)
	
	# Filter to only voxels where Cu > 0
	disp_pos = grid_pos[(grid_values.flatten() > 5).flatten()]

	# Create the data to display in the chart
	spheres = pyapsuite.Spheres(disp_pos)
	context.chart["Grid3D (Cu > 0)"] = spheres


def grid_centers(grid3d):
	"""Create an array of grid voxel center porisiotn positions from the Grid3D"""
	start = grid3d.grid_range.min
	count = grid3d.num_voxels
	step = grid3d.voxel_size

	# Generate coordinate along each dimension
	# Ensure dtype=np.float32 for rendering
	x = np.linspace(start.x + step.x / 2, start.x + step.x * (count.x - 0.5), count.x, dtype=np.float32)
	y = np.linspace(start.y + step.y / 2, start.y + step.y * (count.y - 0.5), count.y, dtype=np.float32)
	z = np.linspace(start.z + step.z / 2, start.z + step.z * (count.z - 0.5), count.z, dtype=np.float32)

	X, Y, Z = np.meshgrid(x, y, z, indexing='ij')
	return np.vstack([X.ravel(), Y.ravel(), Z.ravel()]).T

```