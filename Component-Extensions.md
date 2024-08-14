# ComponentExtensions

The `ComponentExtensions` class provides a set of extension methods for `Component` types in Unity, facilitating common operations such as checking for null values, retrieving or adding components, and ensuring component presence in parent objects.

## Class Definition
```csharp
namespace Strangeman.Utils.Extensions
{
    public static class ComponentExtensions
    { ... }
}
```

## Functionality

### IsNull<T>

- **Description:** Checks if the component is null.
- **Parameters:**
  - `component` (T): The component instance to check.
- **Returns:** `bool` - True if the component is null; otherwise, false.
- **Usage Note:** Use this method to check if a component reference is null.

### OrNull<T>

- **Description:** Returns the component if it is not null; otherwise, returns null. This allows for null propagation in Unity.
- **Parameters:**
  - `component` (T): The component to check.
- **Returns:** T - The component if it is not null; otherwise, null.
- **Usage Note:** This method simplifies conditional logic by returning the component itself or null.

### GetOrNull<T>

- **Description:** Retrieves a component of type <typeparamref name="T"/> from the specified <paramref name="targetObject"/>. If the <paramref name="component"/> is not null, it returns the <paramref name="component"/>. Otherwise, it attempts to retrieve the component from the <paramref name="targetObject"/>.
- **Parameters:**
  - `component` (T): The initial component to check.
  - `targetObject` (GameObject): The GameObject to search for the component if the initial component is null.
- **Returns:** T - The retrieved component or null if no component is found.
- **Exceptions:** Throws an `ArgumentNullException` if <paramref name="targetObject"/> is null.
- **Usage Note:** Use this method to retrieve a component from a GameObject, falling back to the GameObject's own components if necessary.

### Get<T>

- **Description:** Checks if the component is null and initializes it using GetComponent<T>() if it is null.
- **Parameters:**
  - `component` (T): The component instance to check and initialize.
  - `targetObject` (GameObject): The GameObject to find the component on if it is null.
  - `result` (out T): The initialized or retrieved component.
- **Returns:** `bool` - True if the component was successfully retrieved or initialized; otherwise, false.
- **Usage Note:** Use this method to ensure a component is present on a GameObject, initializing it if necessary.

### GetInParent<T>

- **Description:** Retrieves or initializes a component of type T by checking if it is null and using GetComponentInParent<T>() if needed.
- **Parameters:**
  - `component` (T): The component instance to check and initialize.
  - `childObject` (GameObject): A child component used to search for the component in its parent hierarchy.
  - `result` (out T): The initialized or retrieved component.
- **Returns:** `bool` - True if the component was successfully retrieved or initialized; otherwise, false.
- **Usage Note:** Use this method to ensure a component is present in a GameObject's parent hierarchy.

### GetOrAdd<T>

- **Description:** Gets or adds a component of type T to the GameObject associated with the target Component.
- **Parameters:**
  - `component` (T): The component instance to check and initialize.
  - `targetObject` (GameObject): The Component instance whose GameObject is used to find or add the component.
  - `addedComponent` (out T): The initialized or retrieved component of type T.
- **Returns:** `bool` - True if the component was retrieved or added successfully; false if failed to retrieve or add.
- **Usage Note:** Use this method to ensure a component is present on a GameObject, adding it if necessary.

### HasComponentInParent<T>

- **Description:** Checks if the component exists on the GameObject or its parents.
- **Parameters:**
  - `gameObject` (GameObject): The GameObject to which the component is attached.
- **Returns:** `bool` - True if the component exists on the GameObject or its parents; otherwise, false.
- **Usage Note:** Use this method to determine if a component is present on a GameObject or anywhere in its parent hierarchy.

## Usage Example

```csharp
using UnityEngine;
using Strangeman.Utils.Extensions;

public class ExampleUsage : MonoBehaviour
{
    private void Start()
    {
        // Example of IsNull
        Rigidbody rb = GetComponent<Rigidbody>();
        if (rb.IsNull())
        {
            Debug.Log("Rigidbody component is null.");
        }

        // Example of OrNull
        Transform transform = GetComponent<Transform>().OrNull();
        if (transform != null)
        {
            Debug.Log("Transform component is not null.");
        }

        // Example of GetOrNull
        Collider collider = null;
        collider = collider.GetOrNull(gameObject);
        if (collider != null)
        {
            Debug.Log("Collider component retrieved or initialized.");
        }

        // Example of Get
        Renderer renderer;
        if (GetComponent<Renderer>().Get(gameObject, out renderer))
        {
            Debug.Log("Renderer component retrieved.");
        }

        // Example of GetInParent
        Camera camera;
        if (GetComponent<Camera>().GetInParent(gameObject, out camera))
        {
            Debug.Log("Camera component found in parent.");
        }

        // Example of GetOrAdd
        Light light;
        if (GetComponent<Light>().GetOrAdd(gameObject, out light))
        {
            Debug.Log("Light component added or retrieved.");
        }

        // Example of HasComponentInParent
        if (gameObject.HasComponentInParent<Collider>())
        {
            Debug.Log("Collider component exists in parent hierarchy.");
        }
    }
}
```
In this example, various extension methods from ComponentExtensions are used to perform common component operations, including checking for null, retrieving or adding components, and ensuring component presence in parent objects.

## See Also

- [Unity Components](https://docs.unity3d.com/Manual/script-Components.html) - Overview of components in Unity.
- [Extension Methods](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/extension-methods/) - C# extension methods documentation.

