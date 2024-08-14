# MinMaxSliderAttribute

The `MinMaxSliderAttribute` defines a slider range for float fields in Unity's inspector, allowing you to set a minimum and maximum value for a slider in the editor.

## Class Definition
```csharp
namespace Strangeman.Utils.Attributes
{
    [System.AttributeUsage(System.AttributeTargets.Field, AllowMultiple = false)]
    public class MinMaxSliderAttribute : PropertyAttribute
    { ... }
}
```

## Functionality

### MinMaxSliderAttribute

- **Description:** Attribute to create a min-max slider range for float fields.
- **Fields:**
  - `MinSliderValue` (float): The minimum value of the slider.
  - `MaxSliderValue` (float): The maximum value of the slider.
- **Constructor:**
  - Initializes a new instance of the `MinMaxSliderAttribute` with specified min and max values.

### MinMaxSliderValue

- **Description:** A serializable class representing a range of float values for the min-max slider.
- **Fields:**
  - `MinSliderValue` (float): The minimum value of the slider.
  - `MaxSliderValue` (float): The maximum value of the slider.
- **Constructor:**
  - Initializes a new instance with specified min and max values.
- **Implicit Conversions:**
  - From float to `MinMaxSliderValue`: Sets both `MinSliderValue` and `MaxSliderValue` to the same float value.
  - From `MinMaxSliderValue` to float: Returns the average of `MinSliderValue` and `MaxSliderValue`.

## Usage

Apply the `MinMaxSliderAttribute` to a float field to display a slider in the Unity Inspector with the specified range. The `MinMaxSliderValue` class can be used to represent the range and provide implicit conversions for ease of use.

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

- **Slider Display:** The slider will be displayed in the Unity Inspector for any field decorated with the `MinMaxSliderAttribute`, allowing for easy adjustment of values within the specified range.
- **Range Representation:** `MinMaxSliderValue` provides convenient implicit conversions to and from float values, facilitating its use in code.

## See Also

- [Unity PropertyAttribute Documentation](https://docs.unity3d.com/ScriptReference/PropertyAttribute.html)
- [Unity Inspector Customization](https://docs.unity3d.com/Manual/script-PropertyDrawer.html)
- [Working with SerializedProperty](https://docs.unity3d.com/ScriptReference/SerializedProperty.html)
