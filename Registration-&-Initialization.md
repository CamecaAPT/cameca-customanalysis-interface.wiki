```mermaid
sequenceDiagram
participant L as Extension Loader
participant A as AP Suite
participant C as IoC Container
participant R as Extension Registry
participant M as Module
participant E as Extension
link C: IContainerRegistry @ https://github.com/PrismLibrary/Prism/blob/master/src/Prism.Core/Ioc/IContainerRegistry.cs
link C: IContainerProvider @ https://github.com/PrismLibrary/Prism/blob/master/src/Prism.Core/Ioc/IContainerProvider.cs
link R: IExtensionRegistry @ https://github.com/CamecaAPT/cameca-customanalysis-interface/blob/main/Cameca.CustomAnalysis.Interface/IExtensionRegistry.cs
link M: IModule @ https://github.com/PrismLibrary/Prism/blob/master/src/Prism.Core/Modularity/IModule.cs
loop For all services and resources
    A->>+C: Register internal implementations with container
    C-->>-A: 
end
A->>+L:Load Extension Assembly (in AssemblyLoadContext)
L-->>-A:Assembly
A->>+E:Get types implemented IModule
E-->>-A:Type<IModule>[]
A->>+C:Register Type<IModule>[] with container
C-->>-A: 
A->>+C: Resolve extension IModule implementation
C-->>-A: IModule
A->>+M: IModule.RegisterTypes
opt
    note over M,C: Named registrations -> object
    M->>+C: Register Node
    C-->>-M: 
    note over M,C: Named registrations -> object
    M->>+C: Register ViewModel
    C-->>-M: 
    note over M,C: Named singleton registrations -> IDisplayInfo
    M->>+C: Register IDisplayInfo implementations
    C-->>-M: 
    note over M,C: Named registrations -> IAnalysisMenuFactory
    M->>+C: Register IAnalysisMenuFactory implementations
    C-->>-M: 
end
M-->>-A: 
A->>+M: IModule.OnInitialized
opt
    M->>+C: Resolve IExtensionRegistry
    C-->>-M: IExtensionRegistry
    note over R,M: Set default location with AnalysisViewLocation param
    M->>+R: IExtensionRegistry.RegisterAnalysisView
    R-->>-M: 
    M->>+R: IExtensionRegistry.RegisterPreview
    R-->>-M: 
end
M-->>-A: 
```