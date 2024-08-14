# StaticFieldClearer

## Overview

The `StaticFieldClearer` class is designed to automatically clear static fields marked with the `ClearOnLoadAttribute` during subsystem registration in Unity. This class ensures that specified static fields are reset to their default values when the subsystem is initialized, which is useful for maintaining clean state management in your Unity projects.

## Class Definition

```csharp
namespace Strangeman.Editor
{
    public class StaticFieldClearer
    { ... }
}
```
## Methods
`ClearFieldsWithAttribute`
```csharp
[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
public static void ClearFieldsWithAttribute()
```
### Description

Clears fields marked with the ClearOnLoadAttribute on subsystem registration. This method is automatically called when the Unity subsystem is initialized.
### Behavior
  * Logs a message indicating the start of the clearing process.
  * Finds all static fields with the ClearOnLoadAttribute using reflection.
  * Ensures each field is static and not a generic parameter.
  * Sets the field to its default value.
  * Logs a message if the ClearOnLoadAttribute includes a custom message.
`GetDefaultValue`
```csharp
private static object GetDefaultValue(Type type)

```
### Description

Gets the default value for a given type.
### Parameters

  * type (Type): The type for which to get the default value.

### Returns

  * object: The default value of the specified type. Returns null for reference types and uses Activator.CreateInstance for value types.
## Usage Example
```csharp
using Strangeman.Utils.Attributes;

public class Example
{
    [ClearOnLoad("Resetting myStaticField.")]
    public static int myStaticField;
    [ClearOnLoad]
    public static float myFloatField;
}

```
## Additional Information
  * Subsystem Registration: [Unity's runtime initialization](https://docs.unity3d.com/ScriptReference/RuntimeInitializeOnLoadMethodAttribute.html) to ensure fields are cleared at the appropriate time, inside of editor and builds.
  * Reflection in C#: [Microsoft](https://learn.microsoft.com/en-us/dotnet/api/system.reflection?view=net-8.0)
