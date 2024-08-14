# IVisitor and IVisitable Interfaces Documentation
The `IVisitor` and `IVisitable` interfaces define a visitor pattern where an object of type `IVisitable` can be visited by an implementation of `IVisitor`. This pattern allows operations to be performed on objects of various types without modifying their classes.

## Class Definition
```csharp
namespace Strangeman.Utils.Visitor
{
    public interface IVisitor
    { ... }

    public interface IVisitable
    { ... }
}
```

## Methods

### `void Visit<T>(T visitable) where T : IVisitable`
Visits an object of type `T` that implements `IVisitable`.

- **Parameters:**
  - `visitable` (T): The visitable object to be visited.
- **Type Parameter:**
  - `T` (IVisitable): The type of the visitable object, which must implement `IVisitable`.

### `void Accept(IVisitor visitor)`
Accepts a visitor and allows it to visit the object.

- **Parameters:**
  - `visitor` (IVisitor): The visitor that will visit this object.

## Usage Example

To use these interfaces, implement `IVisitable` in your class to define how the object accepts visitors. Implement `IVisitor` in a class to define what happens when the visitor visits an object.

## Additional Information

- **Visitor Pattern:** This pattern separates algorithms from the objects on which they operate, allowing new operations to be added without modifying the objects.
- **Extensibility:** The use of the visitor pattern facilitates adding new operations or extending existing ones without changing the `IVisitable` implementations.

## See Also

- [Visitor Pattern](https://en.wikipedia.org/wiki/Visitor_pattern) - Overview of the Visitor design pattern.
- [IVisitor Interface](https://docs.microsoft.com/en-us/dotnet/api/system.componentmodel.design.idesignerhost) - Example of a visitor-like interface in .NET.
- [Design Patterns in C#](https://docs.microsoft.com/en-us/visualstudio/modeling/design-patterns?view=vs-2019) - Documentation on various design patterns, including the Visitor pattern.
