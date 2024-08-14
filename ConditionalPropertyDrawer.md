# ConditionalPropertyDrawer

The `ConditionalPropertyDrawer` is a custom property drawer for `ConditionalAttribute`. It conditionally displays properties in the Unity Inspector based on a specified condition. This functionality allows developers to control when certain fields are shown in the Inspector based on dynamic conditions.

## Class Definition
```csharp

namespace Strangeman.Editor
{
    [CustomPropertyDrawer(typeof(ConditionalAttribute))]
    public class ConditionalPropertyDrawer : PropertyDrawer
    { ... }
}

```

## Functionality

### OnGUI

- **Description:** Draws the property field in the Inspector if the condition specified by the `ConditionalAttribute` is met.
- **Parameters:**
  - `position` (Rect): The position and size of the property field in the Inspector.
  - `property` (SerializedProperty): The serialized property to draw.
  - `label` (GUIContent): The label to display next to the property field.
- **Behavior:** Calls the `ShouldShowProperty` method to determine if the property should be shown. If the condition is met, the property field is rendered using `EditorGUI.PropertyField`.

### GetPropertyHeight

- **Description:** Returns the height of the property field in the Inspector based on the condition specified by the `ConditionalAttribute`.
- **Parameters:**
  - `property` (SerializedProperty): The serialized property to measure.
  - `label` (GUIContent): The label to display next to the property field.
- **Returns:** The height of the property field if the property should be displayed; otherwise, returns 0.

### ShouldShowProperty

- **Description:** Determines if the property should be displayed based on the result of the specified condition method.
- **Parameters:**
  - `property` (SerializedProperty): The serialized property being evaluated.
  - `conditionalAttribute` (ConditionalAttribute): The attribute used to determine the display condition.
- **Returns:** `True` if the property should be displayed; otherwise, `false`.

## Usage

To use the `ConditionalPropertyDrawer`, apply the `ConditionalAttribute` to a property. The `ConditionalPropertyDrawer` will then handle the visibility of this property in the Unity Inspector based on the condition defined in the attribute.

## Additional Information

- **Attribute Usage:** Apply the `ConditionalAttribute` to fields that should be conditionally displayed in the Inspector.
- **Integration:** This drawer is automatically used by Unity when `ConditionalAttribute` is applied.

## See Also

- [ConditionalAttribute Documentation](#)  <!-- Link to the ConditionalAttribute documentation if available -->
- [Unity Property Drawers Documentation](https://docs.unity3d.com/Manual/script-PropertyDrawer.html)
- [Reflection in C#](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/reflection)

