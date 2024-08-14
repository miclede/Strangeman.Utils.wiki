# Builder<B>

The `Builder<B>` abstract class provides a foundation for creating instances of type `B`. It includes mechanisms to register and retrieve member values, manage member information caching, and handles member information efficiently through reflection.

## Class Definition
```csharp
namespace Strangeman.Utils.Builder
{
    public abstract class Builder<B> : IBuild<B>
    { ... }
}
```

## Functionality

### With<T>

- **Description:** Registers a value for a member with the specified name and type.
- **Parameters:**
  - `memberName` (string): The name of the member to register.
  - `value` (T): The value to associate with the member.
- **Returns:** `IBuild<B>` - The current builder instance for chaining.
- **Exceptions:** Throws an `Exception` if the member is not found.
- **Usage Note:** Use this method to set values for members in a fluent manner before building the final instance.

### Get<T>

- **Description:** Retrieves the value of a member with the specified name and type.
- **Parameters:**
  - `memberName` (string): The name of the member to retrieve.
- **Returns:** T - The value associated with the member, or the default value if not found.
- **Usage Note:** This method allows access to values registered in the builder.

### GetCachedMembers

- **Description:** Retrieves member information from the cache or performs reflection to get it.
- **Parameters:**
  - `memberName` (string): The name of the member to retrieve information for.
- **Returns:** `MemberInfo[]` - An array of `MemberInfo` corresponding to the member name.
- **Usage Note:** This method caches member information to optimize reflection operations.

### Build

- **Description:** Abstract method to build and return an instance of type `B`.
- **Returns:** B - An instance of type `B`.
- **Usage Note:** Derived classes must implement this method to provide the actual construction logic for type `B`.

## Usage

To use the `Builder<B>` class, create a derived class that implements the `Build` method to construct instances of type `B`. Use `With` to register values and `Get` to retrieve them.

```csharp
using System;
using Strangeman.Utils.Builder;

public class MyObject
{
    public string Name { get; set; }
    public int Age { get; set; }
}

public class MyObjectBuilder : Builder<MyObject>
{
    public override MyObject Build()
    {
        return new MyObject
        {
            Name = Get<string>("Name"),
            Age = Get<int>("Age")
        };
    }
}

// Usage
var builder = new MyObjectBuilder();
var myObject = builder
    .With("Name", "Jane Doe")
    .With("Age", 25)
    .Build();

// myObject.Name is "Jane Doe"
// myObject.Age is 25


```
In this example, MyObjectBuilder extends Builder<MyObject> to provide the implementation for building MyObject instances. Values are registered using the With method, accessed using Get, and the final object is created using the Build method.

## Additional Information

- **Caching:** Member information is cached to improve performance and avoid redundant reflection operations.
- **Thread Safety:** The `ConcurrentDictionary` ensures thread-safe caching of member information.

## See Also

- [IBuild Interface](https://github.com/miclede/Strangeman.Utils/wiki/IBuild) - IBuild in Utils
- [Builder Pattern](https://en.wikipedia.org/wiki/Builder_pattern) - Overview of the Builder design pattern.
- [Reflection in C#](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/reflection/) - Explanation of reflection in C#.

