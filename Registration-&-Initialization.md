## Diagram
* Extension Loader: The component of AP Suite responsible for dynamically loading the extension DLLs and dependencies into an dedicated [AssemblyLoadContext](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.loader.assemblyloadcontext?view=net-6.0)
* AP Suite: The main application
* IoC Container: The inversion of control container instance provided by the Prism framework. Types are registered for later resolution and dependency injection.
* Extension Registry: The internal implementation of the IExtensionRegistry interface. The implemented instances is the responsibility of AP Suite. The public interface allows extension components to access the instance using the IoC Container to register extension views.
* Module: A public implementation of IModule that AP Suite uses as the entry point for registering and initializing the the extension.
* Extension: The extension assembly (DLL) and dependencies. This should expose at least one public type implementing IModule.

Extension Loader, AP Suite, IoC Container, and Extension Registry are all components of the main AP Suite process. Module and Extension are components of the extension DLL and are loaded in a separate AssemblyLoadContext. The IoC container is available to the extension to so that access to the AP Suite internal implementations of the public interfaces can be accessed.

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