# Bootstrapper<T>

The `Bootstrapper<T>` class is an abstract base class designed to manage the initialization (or "bootstrapping") of a specific type of `Component` in Unity. It ensures that the bootstrapping process is executed exactly once, even in concurrent scenarios. The class uses thread-safe mechanisms to achieve this, including locking and exception handling.

## Class Definition
```csharp
namespace Strangeman.Utils
{
    [DisallowMultipleComponent]
    public abstract class Bootstrapper<T> : MonoBehaviour, IInitializable where T : Component
    { ... }
}
```

## Functionality

### Component

- **Description:** Retrieves the component of type `T` attached to the game object. If the component is not yet initialized, it will be fetched using a utility method.
- **Return Type:** `T`
- **Access Modifier:** `internal`

### Initialize

- **Description:** Ensures that the bootstrap process for the component type `T` is executed exactly once. This method is thread-safe and includes logging for the start of the process and error handling.
- **Parameters:**
  - `arg0` (object): Optional argument that can be passed to the initialization process.
- **Behavior:** 
  - Checks if the component has already been bootstrapped.
  - Uses a lock to prevent concurrent execution.
  - Logs the start of the bootstrapping process.
  - Calls the `Bootstrap` method.
  - Logs and rethrows exceptions if errors occur.

### Bootstrap

- **Description:** An abstract method that must be implemented by derived classes to define the specific bootstrapping process for the component.
- **Access Modifier:** `protected`
- **Return Type:** `void`

## Usage

To use the `Bootstrapper<T>`, create a derived class that specifies the type of component to bootstrap and implements the `Bootstrap` method to define the specific initialization logic.

```csharp
using UnityEngine;

namespace Strangeman.Utils
{
    public class MyComponentBootstrapper : Bootstrapper<MyComponent>
    {
        protected override void Bootstrap()
        {
            // Implement your bootstrapping logic here.
            Debug.Log("MyComponent has been bootstrapped.");
            // Example: Initialize or configure the component.
        }
    }
}

```

In this example, MyComponentBootstrapper derives from Bootstrapper<MyComponent> and implements the Bootstrap method to define what should happen when MyComponent is bootstrapped. The Initialize method ensures that Bootstrap is called only once, even if multiple threads attempt to initialize the component concurrently.

## Additional Information

- **Thread Safety:** The `Initialize` method is thread-safe and ensures that the bootstrap process is executed only once.
- **Logging:** Includes logging for both the start of the bootstrapping process and errors during execution.
- **Component Initialization:** Uses a utility method to fetch the component if it is not already initialized.

## See Also

- [IInitializable Documentation](https://github.com/miclede/Strangeman.Utils/wiki/IInitializable)
- [MonoBehaviour Documentation](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)
- [Thread Safety in C#](https://docs.microsoft.com/en-us/dotnet/standard/threading/thread-safety)
