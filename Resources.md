# Resources

## Public Properties

### AnalysisSetTitle

|   |   |
|---|---|
| Returns  | `string` |
| Nullable | false |

Title of the analysis set.

### SelectedNode

|   |   |
|---|---|
| Returns  | `INodeResource` |
| Nullable | true |

Resources for the currently selected node in the analysis tree.

### Events

|   |   |
|---|---|
| Returns  | `IEventAggregator` |
| Nullable | false |

Event aggregator for managing and publishing events.

### MainChart

|   |   |
|---|---|
| Returns  | `IChart3D` |
| Nullable | false |

Main 3D chart for visualizing data.

### ChartObjects

|   |   |
|---|---|
| Returns  | `IRenderDataFactory` |
| Nullable | false |

Factory for creating render data objects.

### ColorMap

|   |   |
|---|---|
| Returns  | `IColorMapFactory` |
| Nullable | false |

Factory for creating color maps.

### Visibility

|   |   |
|---|---|
| Returns  | `INodeVisibilityControl` |
| Nullable | false |

Control for node visibility.

### MenuFactory

|   |   |
|---|---|
| Returns  | `INodeMenuFactory` |
| Nullable | false |

Factory for creating node menus.

### DataState

|   |   |
|---|---|
| Returns  | `INodeDataState` |
| Nullable | false |

State of the node data.

### CanSaveState

|   |   |
|---|---|
| Returns  | `ICanSaveState` |
| Nullable | false |

Indicates whether the state can be saved.

### IonDisplayInfo

|   |   |
|---|---|
| Returns  | `IIonDisplayInfo` |
| Nullable | false |

Information for displaying ions.

### Dialog

|   |   |
|---|---|
| Returns  | `IDialogService` |
| Nullable | false |

Service for displaying dialogs.

### ExperimentInfo

|   |   |
|---|---|
| Returns  | `IExperimentInfo` |
| Nullable | true |

Information about the current experiment.

### ExperimentFileName

|   |   |
|---|---|
| Returns  | `string` |
| Nullable | true |

File name of the current experiment.

### ElementDataService

|   |   |
|---|---|
| Returns  | `IElementDataSetService` |
| Nullable | false |

Service for managing element data sets.

### FormulaIsotopeCalculator

|   |   |
|---|---|
| Returns  | `IIonFormulaIsotopeCalculator` |
| Nullable | false |

Calculator for ion formula isotopes.

### Progress

|   |   |
|---|---|
| Returns  | `IProgressDialog` |
| Nullable | false |

Dialog for displaying progress.

## Public Methods

### RefreshExperimentInfo

|   |   |
|---|---|
| Returns  | `void` |

Refreshes the information about the current experiment.

### EnsureRequiredSectionsAvailable

|   |   |
|---|---|
| Returns  | `Task<bool>` |
| Parameters | `IIonData ionData`, `IEnumerable<string> requiredSections`, `IProgress<double>? progress = null`, `CancellationToken cancellationToken = default` |

Ensures that the required sections are available in the ion data.