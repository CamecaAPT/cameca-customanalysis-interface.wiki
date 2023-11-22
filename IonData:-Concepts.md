# Analysis Tree
The [IIonData](https://github.com/CamecaAPT/cameca-customanalysis-interface/blob/main/Cameca.CustomAnalysis.Interface/Resources/IonData/IIonData.cs) interface is the main object accessing reconstruction data. The implementing object exposes most information stored in the APT file associated with the current analysis tree.

To fully understand the core IonData made available through the IIonData interface, it is important to first understand the Analysis Tree structure.

```
Top Level ROI
├── Cube ROI
│   ├── Analysis 1
│   └── Cylinder ROI
│       ├── Analysis 6
│       └── Analysis 7
├── Interface Subgroup ROI
│   ├── Analysis 2
│   └── Analysis 3  
├── Analysis 4
└── Analysis 5
```

Each analysis tree is a collection of analyses applied to a reconstruction. Items in the analysis tree will be referred to as "nodes". Nodes can be either an analysis node or an ROI ("region of interest") node. Analysis nodes are always created under an ROI node (including the Top Level ROI). They take the data from their parent ROI in the tree and apply an analysis, generally outputting a dataset or updating a chart. ROI nodes create a subset of their parent data. They do not transform the parent dataset, rather they only filter the data that exists in the parent. This can be thought of as a way to view a subset of the parent data. The most common types of ROI are spatial; the data is filtered based on the position data falling into some boundary. An analysis that is a child of the ROI will only use the data filtered by the ROI. For example, a cube ROI defines cubic region in space, and the data that is passed to any child analysis is only from points where the reconstructed position falls within the cube volume.

In the example above, "Analysis 1" is a child of "Cube ROI", itself a child of "Top Level ROI". The ions that contributed to the "Analysis 1" are therefore only those ions for which their position falls within the cubic region that defines the bounds of "Cube ROI". "Cube ROI" itself simply stores a reference to this cubic region and the parent data source. When "Analysis 1" is run, it will ask its parent "Cube ROI" for a collection of ion data records. "Cube ROI" in turn will ask "Top Level ROI" for a collection of ion data records. Having reached the top, "Top Level ROI" (being a special case where itself has no parent) returns all the ions in the reconstruction. "Cube ROI" takes this input (all ions in the dataset), and applies the cubic region filter. It then returns that data (all the ions from the dataset within the cubic region) back to "Analysis 1". "Analysis 1" now can compute the analysis using the filtered data it received.

# IonData
The core data object that is passed along at each step is refereed to as "IonData". This is a data object that is input into analysis from the parent ROI (or Top Level ROI), and is the data that is passed into and returned out of and ROI. It is important to note that the IonData is filtered if it passed through and ROI, meaning that ion counts or boundaries may be different at different locations in the tree. This is all opaque to any individual analysis. If a developer creates an analysis, one of the core inputs will be this IonData object. However, this IonData may have different data depending on where the analysis is created in the Analysis Tree. The methods of accessing information is always the same, but the results may be different.

For example, assume the "Top Level ROI" in the example has 1000 ions. Also assume that the "Cube ROI" defines a cube around half the ions, so it filters the total dataset to only the 500 ions inside the cubic region. If an analysis is created at the position of "Analysis 4", the parent is the Top Level ROI, so the IonData that is provided to this instance of the analysis will have all 1000 ions. Now a new instance of the same type of analysis is created at the position of "Analysis 1". This copy of the analysis will also receive an IonData instance, but in this case the ion count will only be 500, and reading all the data in the IonData object will only return the 500 ions inside the cube. This is important to remember when creating an analysis extension for AP Suite. Depending on the location the analysis is created in the Analysis Tree, the IonData object may not provide access to the entire source reconstruction data set.

There *are* ways of accessing the full dataset from any position in the analysis tree, but doing so is discouraged unless absolutely necessary. This is confusing for users when it becomes unclear what data is being used. For example, consider if "Analysis 2" used the "Interface Subgroup ROI" data as expected, but "Analysis 3" was a custom analysis that forced use of the Top Level ROI data. When looking at these side by side, it may not be clear that the source data is not the same, despite both being next to each other in the Analysis Tree. It is therefore always recommended to use the provided IonData rather than using the advanced tools to retrieve the top level (or other ROI) IonData instance. If doing so is absolutely necessary, it is recommended to prominently display in your analysis interface some indication of what data is being used.

# APT File
At its core, IonData is a tool for accessing information directly out of the APT format reconstruction file. Each Analysis Tree has one opened APT format reconstruction file. This is the special source of the data in the Top Level ROI node. Methods of accessing data in the IonData object therefore roughly correspond to reading from the reconstruction APT file. There are references to section, similar to the section in the APT file format. The APT file must have a "Position" and "Mass" section. These are used to create the main 3D plot and mass spectrum histogram from which ranging is used over the mass/charge ratio data to define specific ion types. Notice that the IonData correspondingly has the same "Position" and "Mass" sections accessibly by default.

# Sections
Sections must have a unique name in the APT file. Sections in an analysis may be filtered to that region, but recall this is a filter over the Top Level ROI, which itself gets data from the APT file. This means that any data section read/written in an analysis is not a separate instance associated with that analysis instance. Regardless of location in the analysis tree, reading a section will return the same underlying data from the APT file.

### Important Considerations
Remember that multiple analysis instances can be created in an analysis tree. Each of these analysis might read from a custom section "CustomAnalysisData", but remember that both of these are reading/writing to the same singular "CustomAnalysisData" section in the underlying APT file. This is especially important as ROI regions can overlap. Therefore, the IonData from each analysis may contains some of the same ions in multiple analysis instances. If a section is written to from an analysis, the last analysis to write will overwrite other data.

### Example
- "CustomAnalysisData" is a section in an IonData containing 5 ions. It is composed of 5 integer values, all defaulting to 0.

`0, 0, 0, 0, 0`
- There are two ROIs, "ROI 1" and "ROI 2". "ROI 1" includes ion indices (0, 1, 2). "ROI 2" include ion indices (2, 3, 4). *Note that these overlap, and both contain ion index 2.*
- A custom analysis writes the value '1' to "CustomAnalysisData".

`1, 1, 1, 0, 0` *Note that only ions 0, 1, 2 are updated, as those are the ions upon with "ROI 1" is filtered. All other ions are left unchanged.*
- Another instance of the custom analysis under "ROI 2" is run, and this instance writes the value 2.

`1, 1, 2, 2, 2` *Note that ions 2, 3, 4 are updates, and 0, 1 are left unchanged as those are not considered by "ROI 2".*

❗ **Ion 2 was overwritten despite inclusion in "ROI 1"** ❗
- If "ROI 1" now reads the "CustomAnalysisData" section information, the output will no longer be the same as what was previously written in this analysis instance.

`1, 1, 2`

This is the most important aspect of IonData section data to remember. All section information for a unique name in the analysis tree represents the same data section in the data set. If it is necessary to have an entirely unique section of data for each created instance of an analysis, it is insufficient to just use a fixed string constant (like "CustomAnalysisData") or the string name of the custom analysis. To create a unique section for each created analysis instance, generate a unique identifier (possibly using either custom logic to increment a value or a globally unique identifier such as `Guid.NewGuid().ToString()`). Save this unique section name with the analysis instance data so the section data can be retrieved at a later time.

❗ While IonData is roughly analogous to reading/writing to the APT file, it technically contains more metadata, and often does not provide all the data from the APT file if accessed in and ROI. It is basically a *simulated* APT file for a given ROI. However, it is very important to remember that all the information is still backed by a single APT file for the entire data set. ❗

# Virtual Sections
IonData can also contain "virtual" sections. These are sections that are not read from the APT file, but are added to the IonData object when the application is running to simplify data access. The most common example is the "IonTypes" section. This data does not exist in the APT file, rather it is calculated when the Analysis Tree is created, loaded, or when ranging information is changed. This information only exists in the application memory, but access is provided through the IonData object. This allows a single pattern of data access; when reading through the data sections, it is then possibly to read for example both position and ion type information without having to correlate the ions to a separate collection. This is important for large dataset where all the data in a section may not fit in memory and the section data is accessed in a series of blocks (or "chunks") instead of all at once. Ensuring that all sizes are the same when reading multiple sections could be difficult to keep reconciled, but when these virtual sections are accessible through IonData, this is all provided out of the box. Additionally, it is important when considering the IonData filtering functionality. By storing ion data as virtual sections rather than separate data structures, when the IonData is filtered through ROIs, the virtual sections are filtered as well. This means a developer doesn't have to keep track of which ions are included in the ROI region an correlate that to an unfiltered separate list.

Due to these benefits, if storing any data that correlated to each ion, i.e. there exists one data record per ion, then it is strongly recommended to write it to IonData as a section. If it is data that may not be a good candidate for writing persistently to the APT file on save, then consider writing as a virtual section.

# Saving
When IonData section information is modified, it is not immediately update in the source reconstruction file. The source APT file is read into memory when the analysis tree is created or opened, and only written back out the APT file when the analysis tree is saved in AP Suite. If data is written to a section, or a section is added/deleted, etc, then the analysis tree is closed without saving, then no changes are made to the APT file.