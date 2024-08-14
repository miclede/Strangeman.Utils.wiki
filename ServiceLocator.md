# ServiceLocator

The `ServiceLocator` class is a MonoBehaviour-based service locator that provides a mechanism to register, retrieve, and manage services. It supports global and local configurations and ensures the global instance persists across scene loads if configured.

## Class Definition

```csharp
namespace Strangeman.Utils.Service
{
    public class ServiceLocator : MonoBehaviour
    { ... }
}
```

## Enum

### LocatorConfiguration

- **Local**: Use a local instance of the `ServiceLocator`.
- **Global**: Use a global instance of the `ServiceLocator`.

## Fields

- **_global** (`ServiceLocator`): Static reference to the global `ServiceLocator` instance.

- **_services** (`ServiceManager`): The internal service manager responsible for handling service registrations and retrievals.

- **k_globalServiceLocatorName** (`string`): The name assigned to the global `ServiceLocator` GameObject.

## Methods

### ConfigureGlobal

- **Description:** Configures the `ServiceLocator` as a global instance and optionally prevents it from being destroyed on load.
- **Parameters:**
  - `dontDestroyOnLoad` (`bool`): If true, the `ServiceLocator` will persist across scene loads.
  
### For

- **Description:** Retrieves the appropriate `ServiceLocator` instance based on the specified configuration.
- **Parameters:**
  - `component` (`Component`): The component to search from.
  - `config` (`LocatorConfiguration`): Specifies whether to use a global or local locator.
- **Returns:** The located `ServiceLocator` instance or `null` if not found.

### Global

- **Description:** Retrieves the global `ServiceLocator` instance, creating one if it doesn't exist.

### Register

- **Description:** Registers a service of type `T`.
- **Parameters:**
  - `service` (`T`): The instance of the service to register.
- **Returns:** The current `ServiceLocator` instance for method chaining.

### GetOut

- **Description:** Retrieves a registered service of type `T`.
- **Parameters:**
  - `service` (`out T`): Output parameter to hold the retrieved service instance.
- **Returns:** The current `ServiceLocator` instance for method chaining.
- **Exception:** Throws `ArgumentException` if the service cannot be found.

### GetMonoService

- **Description:** Retrieves a registered MonoBehaviour-based service of type `T`, creating one if it doesn't exist.
- **Parameters:**
  - `service` (`out T`): Output parameter to hold the retrieved service instance.
- **Returns:** The current `ServiceLocator` instance for method chaining.
- **Exception:** Throws `ArgumentException` if the service cannot be located or created.

### BindServiceRegistered

- **Description:** Binds a listener to the `ServiceRegistered` event.
- **Parameters:**
  - `listener` (`Action<Type, object>`): The listener to be invoked when a service is registered.

### UnbindServiceRegistered

- **Description:** Unbinds a listener from the `ServiceRegistered` event.
- **Parameters:**
  - `listener` (`Action<Type, object>`): The listener to be removed.

### BindServiceUnregistered

- **Description:** Binds a listener to the `ServiceUnregistered` event.
- **Parameters:**
  - `listener` (`Action<Type>`): The listener to be invoked when a service is unregistered.

### UnbindServiceUnregistered

- **Description:** Unbinds a listener from the `ServiceUnregistered` event.
- **Parameters:**
  - `listener` (`Action<Type>`): The listener to be removed.

### OnDestroy

- **Description:** Handles the destruction of the `ServiceLocator`, clearing the global instance if necessary.

## Usage

The `ServiceLocator` class is used to manage service instances within a Unity project. It can be configured to act globally across scenes or locally within a single scene. Services are registered and retrieved through the `ServiceLocator`, and it supports event-based notifications for service registration and unregistration.

## See Also

- [ServiceManager](https://github.com/miclede/Strangeman.Utils/wiki/ServiceManager) - Overview of the `ServiceManager` class.
- [GlobalMonoService<T>](https://github.com/miclede/Strangeman.Utils/wiki/GlobalMonoService) - Base class for MonoBehaviour-based global services.