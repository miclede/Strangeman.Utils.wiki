# TypeExtensions

The `TypeExtensions` class provides an extension method for retrieving the type of a member based on the provided `MemberInfo`.

## Class Definition
```csharp
namespace Strangeman.Utils.Extensions
{
    public static class TypeExtensions
    { ... }
}
```

## Functionality

### GetMemberInfoType

- **Description:** Retrieves the type of a member based on the `MemberInfo` provided.
- **Parameters:**
  - `memberInfo` (MemberInfo): The `MemberInfo` instance representing the member.
- **Returns:** `Type` - The type of the member (e.g., field type, property type, return type of method, event handler type).
- **Exceptions:**
  - `ArgumentException` - Thrown if the `MemberInfo` type is unsupported.
- **Usage Note:** Use this method to obtain the type information of a member from its `MemberInfo`. It supports fields, properties, methods, and events.

## Usage Example

```csharp
using System;
using System.Reflection;
using Strangeman.Utils.Extensions;

public class ExampleUsage
{
    public int MyField;
    public string MyProperty { get; set; }
    public event Action MyEvent;

    public void MyMethod() { }

    public void Test()
    {
        // Get FieldInfo
        FieldInfo fieldInfo = typeof(ExampleUsage).GetField("MyField");
        Type fieldType = fieldInfo.GetMemberInfoType();
        Console.WriteLine($"Field type: {fieldType}"); // Output: System.Int32

        // Get PropertyInfo
        PropertyInfo propertyInfo = typeof(ExampleUsage).GetProperty("MyProperty");
        Type propertyType = propertyInfo.GetMemberInfoType();
        Console.WriteLine($"Property type: {propertyType}"); // Output: System.String

        // Get MethodInfo
        MethodInfo methodInfo = typeof(ExampleUsage).GetMethod("MyMethod");
        Type methodReturnType = methodInfo.GetMemberInfoType();
        Console.WriteLine($"Method return type: {methodReturnType}"); // Output: System.Void

        // Get EventInfo
        EventInfo eventInfo = typeof(ExampleUsage).GetEvent("MyEvent");
        Type eventHandlerType = eventInfo.GetMemberInfoType();
        Console.WriteLine($"Event handler type: {eventHandlerType}"); // Output: System.Action
    }
}

```
In this example, the GetMemberInfoType extension method is used to retrieve the types of various members, including fields, properties, methods, and events, demonstrating its use with FieldInfo, PropertyInfo, MethodInfo, and EventInfo.
## See Also

- [System.Reflection Namespace](https://docs.microsoft.com/en-us/dotnet/api/system.reflection) - Overview of reflection in .NET.
- [FieldInfo Class](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.fieldinfo) - Represents a field in a class or an object.
- [PropertyInfo Class](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.propertyinfo) - Represents a property of a class.
- [MethodInfo Class](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo) - Represents a method.
- [EventInfo Class](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.eventinfo) - Represents an event.

