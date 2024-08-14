# ServiceManager

The `ServiceManager` class manages the registration and retrieval of services using a dictionary-based storage system. It supports thread-safe operations and event notifications for service registration and unregistration.

## Class Definition

```csharp
namespace Strangeman.Utils.Service
{
    public class ServiceManager
    { ... }
}
```

## Functionality

### Fields

- **_services** (`Dictionary<Type, object>`): Stores registered services by their type.
- **_lock** (`object`): Provides synchronization for thread-safe operations.

### Events

- **ServiceRegistered** (`Action<Type, object>`): Triggered when a service is successfully registered.
- **ServiceUnregistered** (`Action<Type>`): Triggered when a service is successfully unregistered.

### Methods

- **Get<T>**
  - **Description:** Retrieves a registered service of type `T`.
  - **Type Parameters:** `T` - The type of service to retrieve.
  - **Returns:** The registered service.
  - **Exceptions:** `ArgumentException` - Thrown when no service of type `T` is registered.

- **GetThreadSafe<T>**
  - **Description:** Retrieves a registered service of type `T` in a thread-safe manner.
  - **Type Parameters:** `T` - The type of service to retrieve.
  - **Returns:** The registered service.
  - **Exceptions:** `ArgumentException` - Thrown when no service of type `T` is registered.

- **Register<T>**
  - **Description:** Registers a service of type `T`.
  - **Type Parameters:** `T` - The type of service to register.
  - **Parameters:** `service` - The instance of the service to register.
  - **Returns:** The `ServiceManager` instance for method chaining.

- **RegisterThreadSafe<T>**
  - **Description:** Registers a service of type `T` in a thread-safe manner.
  - **Type Parameters:** `T` - The type of service to register.
  - **Parameters:** `service` - The instance of the service to register.
  - **Returns:** The `ServiceManager` instance for method chaining.

- **Unregister<T>**
  - **Description:** Unregisters a service of type `T`.
  - **Type Parameters:** `T` - The type of service to unregister.
  - **Returns:** The `ServiceManager` instance for method chaining.

- **ContainsService<T>**
  - **Description:** Checks if a service of type `T` is registered.
  - **Type Parameters:** `T` - The type of service to check.
  - **Returns:** `true` if a service of type `T` is registered; otherwise, `false`.

- **Clear**
  - **Description:** Clears all registered services.

- **Count**
  - **Description:** Gets the number of registered services.
  - **Returns:** The count of registered services.

## Usage

The `ServiceManager` class is used for managing services throughout an application, supporting both synchronous and thread-safe operations. It is useful for scenarios where services need to be registered, retrieved, or unregistered dynamically; used in the ServiceLocator.

## See Also

- [ServiceLocator](https://github.com/miclede/Strangeman.Utils/wiki/ServiceLocator) - Used by Service Locator to wrap registration.
- [Dictionary<TKey, TValue>](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2) - Overview of the Dictionary class used for storing services.
- [Thread-Safe Collections](https://docs.microsoft.com/en-us/dotnet/standard/collections/thread-safe) - General information on thread-safe operations.

