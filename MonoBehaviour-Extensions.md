# MonoBehaviourExtensions

The `MonoBehaviourExtensions` class provides extension methods for `MonoBehaviour` instances in Unity, offering utilities for instantiating objects, finding components, executing delayed actions, checking distances, and manipulating GameObjects.

## Class Definition
```csharp
namespace Strangeman.Utils.Extensions
{
    public static class MonoBehaviourExtensions
    { ... }
}
```

## Functionality

### InstantiateMono<T>

- **Description:** Instantiates a `MonoBehaviour` and retrieves the instantiated object.
- **Parameters:**
  - `obj` (T): The original `MonoBehaviour` to instantiate.
  - `result` (out T): The instantiated `MonoBehaviour`.
- **Returns:** `bool` - True if the `MonoBehaviour` was successfully instantiated and retrieved; otherwise, false.
- **Usage Note:** Use this method to create a new instance of a `MonoBehaviour` and retrieve it. The original `MonoBehaviour` must not be null.

### FindComponentInScene<T>

- **Description:** Finds a component of type T in the scene.
- **Parameters:**
  - `monoBehaviour` (MonoBehaviour): The `MonoBehaviour` instance used to perform the search.
- **Returns:** T - The component of type T if found; otherwise, null.
- **Usage Note:** This method allows you to locate a component of type T across the entire scene.

### ExecuteAfterDelay

- **Description:** Executes an action after a specified delay.
- **Parameters:**
  - `monoBehaviour` (MonoBehaviour): The `MonoBehaviour` instance to run the coroutine.
  - `delay` (float): The delay in seconds before executing the action.
  - `action` (System.Action): The action to execute after the delay.
- **Returns:** `IEnumerator` - An `IEnumerator` that can be used with `StartCoroutine`.
- **Usage Note:** Use this method to delay the execution of a specified action.

### IsWithinDistance

- **Description:** Checks if a GameObject is within a certain distance from another GameObject.
- **Parameters:**
  - `monoBehaviour` (MonoBehaviour): The `MonoBehaviour` instance to check the distance from.
  - `target` (GameObject): The target `GameObject` to check the distance to.
  - `distance` (float): The distance threshold.
- **Returns:** `bool` - True if the `GameObject` is within the specified distance; otherwise, false.
- **Usage Note:** This method helps to determine if the `MonoBehaviour`'s `GameObject` is within a specified distance from another `GameObject`.

### DestroyAfterDelay

- **Description:** Destroys a GameObject after a specified delay.
- **Parameters:**
  - `monoBehaviour` (MonoBehaviour): The `MonoBehaviour` instance to start the coroutine.
  - `gameObject` (GameObject): The `GameObject` to destroy.
  - `delay` (float): The delay in seconds before destroying the `GameObject`.
- **Usage Note:** Use this method to schedule the destruction of a `GameObject` after a delay.

### MoveTowards

- **Description:** Moves the GameObject towards a target position over time.
- **Parameters:**
  - `monoBehaviour` (MonoBehaviour): The `MonoBehaviour` instance that will move.
  - `targetPosition` (Vector3): The target position to move towards.
  - `speed` (float): The speed of the movement.
- **Usage Note:** This method moves the `GameObject` towards a specified position at a given speed.

### LookAt2D

- **Description:** Makes the GameObject face a target position in 2D space.
- **Parameters:**
  - `monoBehaviour` (MonoBehaviour): The `MonoBehaviour` instance that will be rotated.
  - `targetPosition` (Vector3): The target position to face.
- **Usage Note:** Use this method to rotate the `GameObject` to face a specified position in 2D space.

## Usage Example
```csharp
using UnityEngine;
using Strangeman.Utils.Extensions;

public class ExampleUsage : MonoBehaviour
{
    public GameObject targetObject;

    private void Start()
    {
        // Example of InstantiateMono
        MonoBehaviour original = this;
        if (original.InstantiateMono(out MonoBehaviour instantiated))
        {
            Debug.Log("MonoBehaviour instantiated successfully.");
        }

        // Example of FindComponentInScene
        var myComponent = this.FindComponentInScene<MyComponent>();
        if (myComponent != null)
        {
            Debug.Log("Found MyComponent in the scene.");
        }

        // Example of ExecuteAfterDelay
        StartCoroutine(this.ExecuteAfterDelay(2f, () =>
        {
            Debug.Log("Action executed after delay.");
        }));

        // Example of IsWithinDistance
        if (this.IsWithinDistance(targetObject, 10f))
        {
            Debug.Log("Target object is within distance.");
        }

        // Example of DestroyAfterDelay
        this.DestroyAfterDelay(targetObject, 5f);

        // Example of MoveTowards
        this.MoveTowards(new Vector3(10f, 0f, 0f), 5f);

        // Example of LookAt2D
        this.LookAt2D(new Vector3(10f, 0f, 0f));
    }
}

```
In this example, various extension methods from MonoBehaviourExtensions are used to perform tasks such as instantiating objects, finding components, executing actions with delays, checking distances, and manipulating GameObjects.

## See Also

- [Unity MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html) - Overview of MonoBehaviour in Unity.
- [Coroutines](https://docs.unity3d.com/Manual/script-Coroutines.html) - Unity documentation on coroutines for delayed actions.

