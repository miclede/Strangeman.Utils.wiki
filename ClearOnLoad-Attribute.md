# ClearOnLoadAttribute
The `ClearOnLoadAttribute` is used to mark static fields that should be automatically cleared to their default values during subsystem registration in Unity. This attribute is leveraged by the `StaticFieldClearer` class, which ensures that fields marked with `ClearOnLoadAttribute` are reset when the subsystem is initialized.

## Class Definition
```csharp
namespace Strangeman.Utils.Attributes
{
    [AttributeUsage(AttributeTargets.Field)]
    public class ClearOnLoadAttribute : Attribute
    { ... }
}
```

## Properties

### `Message`

- **Type:** `string`
- **Description:** An optional message associated with the attribute. This message provides context or additional information regarding the field being cleared and is logged when the field is cleared.

## Constructors

### `ClearOnLoadAttribute`

- **Description:** Initializes a new instance of the `ClearOnLoadAttribute` class. The constructor allows you to provide an optional message, which can be useful for logging or debugging when the field is cleared.

## Usage

To use the `ClearOnLoadAttribute`, apply it to static fields in your code. The `StaticFieldClearer` class will automatically process these fields during subsystem registration, resetting them to their default values.

## Automatic Processing

- **StaticFieldClearer Integration:** The `StaticFieldClearer` class uses reflection to find and clear all static fields marked with `ClearOnLoadAttribute` when the subsystem initializes. This process ensures that specified fields are reset and ready for use without requiring manual intervention.

## Additional Information

- **Attribute Usage:** Apply this attribute to static fields that need to be cleared automatically.
- **Class Integration:** The attribute is automatically processed by `StaticFieldClearer`, which handles the clearing of fields.

## See Also

- [StaticFieldClearer Documentation](https://github.com/miclede/Strangeman.Utils/wiki/StaticFieldClearer)
- [Unity Attributes Documentation](https://docs.unity3d.com/Manual/script-attributes.html)
- [C# Attribute Usage](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/attributes/)
