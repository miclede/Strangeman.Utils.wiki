# IInitializable

The `IInitializable` interface defines a contract for objects that require bootstrapping or initialization functionality. Implementing this interface ensures that classes have a standardized method for initializing or configuring themselves.

## Class Definition
```csharp
namespace Strangeman.Utils
{
    public interface IInitializable
    { ... }
}
```

## Functionality

### Initialize

- **Description:** Ensures that the object is initialized or configured as needed. Implementing classes must provide their specific initialization logic within this method.
- **Parameters:**
  - `arg0` (object): Optional parameter that can be used to pass additional data during initialization.
- **Return Type:** `void`
- **Implementation Note:** Classes implementing this interface should include their own initialization logic within the `Initialize` method.

## Usage

Implement the `IInitializable` interface in your class to provide initialization logic. Ensure that the `Initialize` method is properly implemented to handle any configuration or setup required by the class.

```csharp
using UnityEngine;

namespace Strangeman.Utils
{
    public class MyService : MonoBehaviour, IInitializable
    {
        public void Initialize(object arg0 = null)
        {
            // Implement your initialization logic here.
            Debug.Log("MyService is being initialized.");
            
            // Example: Use the optional parameter if needed
            if (arg0 is string configName)
            {
                Debug.Log($"Initializing with config: {configName}");
            }
        }
    }
}

```

In this example, the MyService class implements the IInitializable interface and provides its own implementation of the Initialize method. The optional parameter arg0 is used to pass additional configuration data during initialization.

## Additional Information

- **Optional Parameter:** The `arg0` parameter allows for flexibility in passing additional data needed for initialization.
- **Standardization:** Implementing this interface standardizes the initialization process across different classes.

## See Also

- [Bootstrapper<T> Documentation](https://github.com/miclede/Strangeman.Utils/wiki/Bootstrapper)
- [MonoBehaviour Documentation](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)
