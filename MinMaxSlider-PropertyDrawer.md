# MinMaxSliderPropertyDrawer

The `MinMaxSliderPropertyDrawer` is a custom property drawer for the `MinMaxSliderAttribute`, which provides a slider with min and max value fields in the Unity Inspector. This allows for a visual representation and easy adjustment of a range of float values.

## Class Definition
```csharp
namespace Strangeman.Editor
{
    [CustomPropertyDrawer(typeof(MinMaxSliderAttribute))]
    public class MinMaxSliderPropertyDrawer : PropertyDrawer
    { ... }
}
```

## Functionality

### OnGUI

- **Description:** Draws the min-max slider and associated fields in the Inspector.
- **Parameters:**
  - `position` (Rect): The position and size of the property field in the Inspector.
  - `property` (SerializedProperty): The serialized property to draw.
  - `label` (GUIContent): The label to display next to the property field.
- **Behavior:** 
  - Verifies that the property is of the correct type (`MinMaxSliderValue`).
  - Retrieves and draws the min and max value fields with a slider.
  - Clamps values to ensure `minValue` is not greater than `maxValue` and both are within the specified range.
  - Updates the serialized properties with the new values.

## Usage

To use the `MinMaxSliderPropertyDrawer`, apply the `MinMaxSliderAttribute` to a field of type `MinMaxSliderValue`. The custom drawer will render a slider in the Unity Inspector with fields for both the minimum and maximum values, allowing for intuitive range adjustments.

```csharp
using UnityEngine;
using Strangeman.Utils.Attributes;

public class ExampleComponent : MonoBehaviour
{
    [MinMaxSlider(0f, 100f)]
    public MinMaxSliderValue sliderValues;
}
```

## Additional Information

- **Label Width:** Defines the width of the min and max value labels.
- **Field Spacing:** Specifies the spacing between the slider and the labels.
- **Validation:** Ensures that the field type matches `MinMaxSliderValue` and provides error handling if properties are not found.

## See Also

- [MinMaxSliderAttribute Documentation](https://github.com/miclede/Strangeman.Utils/wiki/MinMaxSliderAttribute)
- [Unity PropertyDrawer Documentation](https://docs.unity3d.com/Manual/script-PropertyDrawer.html)
- [SerializedProperty Documentation](https://docs.unity3d.com/ScriptReference/SerializedProperty.html)
