# ConditionalAttribute

The `ConditionalAttribute` is used to conditionally show or hide fields in the Unity Inspector based on a boolean condition. This attribute allows developers to manage the visibility of fields dynamically based on specific conditions.

## Class Definition
```csharp
namespace Strangeman.Utils.Attributes
{
    [AttributeUsage(AttributeTargets.Field)]
    public class ConditionalAttribute : PropertyAttribute
    { ... }
}
```

## Functionality

### Fields

- **Show** (bool): Determines whether the field should be shown (`true`) or hidden (`false`).
- **ConditionFunctionName** (string): The name of the method that returns a boolean value indicating the visibility condition of the field.

### Constructor

- **Description:** Initializes a new instance of the `ConditionalAttribute` class.
- **Parameters:**
  - `show` (bool): Whether the field should be shown (`true`) or hidden (`false`).
  - `conditionFunctionName` (string): Name of the method that returns the visibility condition.

## Usage

To use the `ConditionalAttribute`, apply it to a field in your script. Implement a method with the name specified in the `ConditionFunctionName` parameter that returns a boolean value to control the visibility of the field in the Inspector.

```csharp
[SerializeField, Conditional(true, nameof(IsCustomRolloffSelected))] 
private AnimationCurve _customCurve = new AnimationCurve(new Keyframe(0, 1), new Keyframe(10, 0));

[SerializeField, Conditional(false, nameof(IsCustomRolloffSelected))] 
private int _minDistance = 1;

// Method used in ConditionalAttribute
private bool IsCustomRolloffSelected()
{
    // Returns whether the custom rolloff is selected
    return _isCustomRolloffSelected;
}

```


## Additional Information

- **Attribute Usage:** Apply the `ConditionalAttribute` to fields that should be conditionally displayed in the Inspector.
- **Integration:** This attribute is processed by custom property drawers, such as `ConditionalPropertyDrawer`, to control field visibility.

## See Also

- [ConditionalPropertyDrawer Documentation](https://github.com/miclede/Strangeman.Utils/wiki/ConditionalPropertyDrawer)
- [Unity Property Attributes Documentation](https://docs.unity3d.com/Manual/script-PropertyAttribute.html)
- [Attribute Usage in C#](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/attributes/)
