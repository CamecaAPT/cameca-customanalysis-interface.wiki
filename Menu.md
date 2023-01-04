## Overview
Extension may add entries to the AP Suite analysis tree. The content of the context menu is evaluated each time it is displayed. Customization to the analysis tree context menu can be conditional based on the selected item or other state of the analysis tree.

## Menu Items
All items added to analysis tree context menus are defined through implementation of the [IMenuItem](https://github.com/CamecaAPT/cameca-customanalysis-interface/blob/main/Cameca.CustomAnalysis.Interface/Menu/IMenuItem.cs) sentinel interface. This interface has no defined contract itself. There are three implementations provided by the API. These implementations have mappings to the underlying AP Suite menu items. Custom implementations of IMenuItem will not be mapped to any internal menu type and ignored.
* [MenuAction](https://github.com/CamecaAPT/cameca-customanalysis-interface/blob/main/Cameca.CustomAnalysis.Interface/Menu/MenuAction.cs):
  The main menu item that when clicked will invoke the associated [ICommand](https://learn.microsoft.com/en-us/dotnet/api/system.windows.input.icommand?view=net-6.0) implementation
* [SubMenu](https://github.com/CamecaAPT/cameca-customanalysis-interface/blob/main/Cameca.CustomAnalysis.Interface/Menu/SubMenu.cs):
  Contains a collection of other IMenuItem instances in a sub-menu
* [Separator](https://github.com/CamecaAPT/cameca-customanalysis-interface/blob/main/Cameca.CustomAnalysis.Interface/Menu/Separator.cs):
  A visual separator

## Global Menu 
Menu extensions are evaluated each time the context menu is opened. Adding the context menu therefore takes the form of registering a factory class that defines both the location and the item to be added. This class should implement the [IAnalysisMenuFactory](https://github.com/CamecaAPT/cameca-customanalysis-interface/blob/main/Cameca.CustomAnalysis.Interface/Menu/IAnalysisMenuFactory.cs) interface.

## Location
AP Suite allows adding menu items to defined locations in the default context menu. These sub-menus are displayed if at least one menu factory registers a menu item with the respective location.

Locations are defined in the [AnalysisMenuLocation](https://github.com/CamecaAPT/cameca-customanalysis-interface/blob/main/Cameca.CustomAnalysis.Interface/Menu/AnalysisMenuLocation.cs) enum. These default selections were selected to allow for flexibility in locating menu items with relative proximity to similar default actions.

The locations as of AP Suite 6.3.0 are as follows (Fig. 1):
* Analysis: Located under other default analysis creation options. Intended for use by extensions the create an analysis.
* Data Filter: Located at the top of the context menu with ROI creation options. Intended for use by extensions that apply transformations to data for further analysis
* Action: Located in the center of the context menu with other actions that add analysis tree items but may not be traditional analysis items. Intended to be a location for extensions that may not fit into traditional analysis for filter options, or trigger a one-time action without adding any persistent items to the analysis tree.

| ![Figure 1](https://user-images.githubusercontent.com/92824978/210629384-4b855854-1564-4a78-926d-e705cab6099d.png) |
| :------: |
| Figure 1 |

## Menu Creation
Menu factory implementation must implement the [IAnalysisMenuFactory.CreateMenuItem](https://github.com/CamecaAPT/cameca-customanalysis-interface/blob/2174ba09073f2b9e44de0a01a4f1aa331a01eaf1/Cameca.CustomAnalysis.Interface/Menu/IAnalysisMenuFactory.cs#L6) method. This method is called each time the context menu is to be displayed.

The method will be called with an argument created by AP Suite that implement [IAnalysisMenuContext](https://github.com/CamecaAPT/cameca-customanalysis-interface/blob/main/Cameca.CustomAnalysis.Interface/Menu/IAnalysisMenuContext.cs) which provides context for how the menu is being created. This provides the ID of the node that is the target of the context menu. This allows for identifying the source node for the menu and conditionally creating or controlling menu options based on node state. The method must return one of the IMenuItem implementation.

## Custom Node Menu
The default context menu of a custom analysis node can be extended using [INodeMenuFactory](https://github.com/CamecaAPT/cameca-customanalysis-interface/blob/main/Cameca.CustomAnalysis.Interface/Menu/INodeMenuFactory.cs). The appropriate factory instance can be resolved using the [INodeMenuFactoryProvider](https://github.com/CamecaAPT/cameca-customanalysis-interface/blob/main/Cameca.CustomAnalysis.Interface/Resources/Providers/INodeMenuFactoryProvider.cs). An enumerable of IMenuItem instances can then be assigned to the ContextMenuItems property to add custom actions to a custom node context menu.