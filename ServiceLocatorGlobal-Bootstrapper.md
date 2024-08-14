# ServiceLocatorGlobalBootstrapper

The `ServiceLocatorGlobalBootstrapper` class is responsible for configuring the global `ServiceLocator` in the scene. It ensures that the `ServiceLocator` is properly set up and optionally prevents it from being destroyed on scene load.

## Class Definition

```csharp
namespace Strangeman.Utils.Service
{
    [AddComponentMenu("ServiceLocator/Service Locator Global")]
    [RequireComponent(typeof(ServiceLocator))]
    public class ServiceLocatorGlobalBootstrapper : Bootstrapper<ServiceLocator>
    { ... }
}
```

## Functionality

### Fields

- **_dontDestroyOnLoad** (`bool`): Determines whether the `ServiceLocator` should persist between scene loads.

- **_serviceName** (`string`): The name of the `ServiceLocator` service, initialized in the `Awake` method.

### Methods

- **Awake**
  - **Description:** Initializes the `_serviceName` field with the global service locator name.

- **Start**
  - **Description:** Sets the name of the `GameObject` to `_serviceName` if it does not already have that name.

- **Bootstrap**
  - **Description:** Configures the global `ServiceLocator` based on the `_dontDestroyOnLoad` flag. This method is overridden from the `Bootstrapper` class.

## Usage

The `ServiceLocatorGlobalBootstrapper` class is used to ensure that a `ServiceLocator` is set up correctly in a scene and persists if required. It is typically attached to a `GameObject` that needs to maintain a global reference to the `ServiceLocator` across different scenes.

## See Also

- [ServiceLocator](https://github.com/miclede/Strangeman.Utils/wiki/ServiceLocator) - Overview of the `ServiceLocator` class.
- [Bootstrapper<T>](https://github.com/miclede/Strangeman.Utils/wiki/Bootstrapper) - Base class for bootstrapping components.

