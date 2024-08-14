# IBuild<B>

The `IBuild<B>` interface defines the contract for building instances of type `B`. It provides methods for registering values, retrieving values, and constructing the final object, allowing for a fluent and flexible building process.

## Class Definition
```csharp
namespace Strangeman.Utils.Builder
{
    public interface IBuild<B>
    { ... }
}
```

## Functionality

### With<T>

- **Description:** Registers a value for a member with the specified name and type.
- **Parameters:**
  - `memberName` (string): The name of the member to register.
  - `value` (T): The value to associate with the member.
- **Returns:** `IBuild<B>` - The current builder instance for method chaining.
- **Usage Note:** This method allows for setting values in a fluent style, making it easier to configure the object before building it.

### Get<T>

- **Description:** Retrieves the value of a member with the specified name and type.
- **Parameters:**
  - `memberName` (string): The name of the member to retrieve.
- **Returns:** T - The value associated with the member, or the default value if not found.
- **Usage Note:** This method is used to access previously registered values within the builder.

### Build

- **Description:** Constructs and returns an instance of type `B`.
- **Returns:** B - An instance of type `B`.
- **Usage Note:** This method finalizes the building process and returns the constructed object.

## Usage

To use the `IBuild<B>` interface, implement it in a builder class that constructs instances of type `B`. Use the `With` method to register values, `Get` to retrieve them, and `Build` to obtain the final instance. This can be done easily through the Builder<B>

## Additional Information

- **Fluent Interface:** The interface supports a fluent interface design, allowing for method chaining.
- **Type Safety:** Ensure that the type `T` used in `With<T>` and `Get<T>` matches the type expected by the member being registered or retrieved.

## See Also

- [Builder Util](https://github.com/miclede/Strangeman.Utils/wiki/Builder) - Reflective Builder utility.
- [Builder Pattern](https://en.wikipedia.org/wiki/Builder_pattern) - Overview of the Builder design pattern.
- [Fluent Interface](https://en.wikipedia.org/wiki/Fluent_interface) - Explanation of the fluent interface pattern.
