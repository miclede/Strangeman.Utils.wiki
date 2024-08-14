# UnityEventIsolator

The `UnityEventIsolator` struct encapsulates a UnityEvent and an associated integer invoker. This struct allows for isolating a UnityEvent along with a specific integer identifier, which can be useful for managing events and their associated invokers independently.

## Class Definition

```csharp
namespace Strangeman.Utils
{
    public struct UnityEventIsolator
    { ... }
}
```

## Fields

### `UnityEvent uEvent`
Provides access to the `UnityEvent` instance encapsulated by this struct.

- **Type:** `UnityEvent`
- **Access:** Read-only property
- **Description:** The `UnityEvent` that is isolated by this struct.

### `int uEventInvoker`
Provides access to the integer invoker associated with the `UnityEvent`.

- **Type:** `int`
- **Access:** Read-only property
- **Description:** An integer value associated with the `UnityEvent`, used for identification or other purposes.

## Usage Example

To use the `UnityEventIsolator`, you would typically:
1. **Access the UnityEvent**: Retrieve the `UnityEvent` instance from the `uEvent` property and add listeners or invoke it as needed.
2. **Use the Integer Invoker**: Access the integer value through the `uEventInvoker` property for identification or other purposes.

For example, you might use the `UnityEventIsolator` in a MonoBehaviour to manage events and log or utilize the associated integer invoker. This struct allows for clean separation of event management and integer association in Unity-based applications.

## Additional Information

- **Purpose:** The `UnityEventIsolator` provides a way to combine Unity's event system with an integer identifier, which can be useful in scenarios where events need to be managed along with a unique identifier.
- **Serialization:** The `UnityEvent` and integer invoker are serialized fields, which means they can be set through the Unity Inspector in the Unity Editor.
- **Use Cases:** Common use cases include associating specific event handlers with unique identifiers or tracking events with an associated integer value for better management.

## See Also

- [UnityEvent Class](https://docs.unity3d.com/ScriptReference/UnityEvent.html) - Official documentation for the `UnityEvent` class in Unity.
- [SerializeField Attribute](https://docs.unity3d.com/ScriptReference/SerializeField.html) - Documentation for the `SerializeField` attribute used to expose private fields in the Unity Inspector.
- [Structs in C#](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/structures/) - Overview of structs in C# and their usage.

