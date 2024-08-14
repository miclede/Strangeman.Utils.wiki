# GlobalMonoService<T>

The `GlobalMonoService<T>` class is a base class for MonoBehaviour-based global services that automatically register with the `ServiceLocator` upon awakening. It provides mechanisms to locate or create a service instance and ensure it is properly registered.

## Class Definition

```csharp
namespace Strangeman.Utils.Service
{
    public abstract class GlobalMonoService<T> : MonoBehaviour where T : Component
    { ... }
}
```

## Type Parameters

- **T**: The type of MonoBehaviour component that represents the service.

## Methods

### Awake

- **Description:** Automatically registers the current instance with the global `ServiceLocator` when the component is awakened.

### LocateAndRegister

- **Description:** Locates an existing instance of the service in the scene and registers it with the global `ServiceLocator`, or creates a new instance if none is found.
- **Usage:** Call this method to ensure a service instance is available and registered with the `ServiceLocator`.

### Create

- **Description:** Creates a new GameObject instance of the service type and retrieves its component as an instance.
- **Parameters:**
  - `instance` (`out T`): Output parameter to hold the created instance of the service.

## Usage

The `GlobalMonoService<T>` class is used to manage global services within a Unity project. Derived classes should represent specific services and will automatically handle their registration with the global `ServiceLocator` when they are awakened. The `LocateAndRegister` method should be used to ensure the service is either located or created and registered as needed.

```csharp
namespace AudioHelper.Core
{
    [DefaultExecutionOrder(-1)]
    public class AudioManager : GlobalMonoService<AudioManager>
    { ... }
}
```

## See Also

- [ServiceLocator](https://github.com/miclede/Strangeman.Utils/wiki/ServiceLocator) - Overview of the `ServiceLocator` class.
- [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html) - Base class for all scripts in Unity.

