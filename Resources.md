# Resources
```csharp
public interface IResources : INodeResource
{
	string AnalysisSetTitle { get; }
	INodeResource? SelectedNode { get; }
	IEventAggregator Events { get; }
	IChart3D MainChart { get; }
	IRenderDataFactory ChartObjects { get; }
	IColorMapFactory ColorMap { get; }
	INodeVisibilityControl Visibility { get; }
	INodeMenuFactory MenuFactory { get; }
	INodeDataState DataState { get; }
	ICanSaveState CanSaveState { get; }
	IIonDisplayInfo IonDisplayInfo { get; }
	IDialogService Dialog { get; }
	IExperimentInfo? ExperimentInfo { get; }
	void RefreshExperimentInfo();
	string? ExperimentFileName { get; }
	IElementDataSetService ElementDataService { get; }
	IIonFormulaIsotopeCalculator FormulaIsotopeCalculator { get; }
	Task<bool> EnsureRequiredSectionsAvailable(IIonData ionData, IEnumerable<string> requiredSections, IProgress<double>? progress = null, CancellationToken cancellationToken = default);
	IProgressDialog Progress { get; }
	//IViewModelResource? SelectedViewModel { get; }
}
```