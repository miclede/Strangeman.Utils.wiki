## MinMaxSliderDrawer Class

### Overview

The `MinMaxSliderDrawer` class is a custom property drawer for `MinMaxSliderAttribute`. It provides a specialized Inspector UI that includes a slider with fields for minimum and maximum values, enhancing the user experience in Unity's Inspector.

## Class Definition

```csharp

namespace Strangeman.Editor
{
    [CustomPropertyDrawer(typeof(MinMaxSliderAttribute))]
    public class MinMaxSliderDrawer : PropertyDrawer
    { ... }
}
```

### Properties and Methods

- **Constants**
  - `LabelWidth`: Width of the min and max value labels in the Inspector.
  - `FieldSpacing`: Spacing between the slider and the labels.

- **Methods**
  - `OnGUI(Rect position, SerializedProperty property, GUIContent label)`: Renders the min-max slider and associated fields in the Inspector. This method ensures that the property being drawn is of the correct type (`MinMaxSliderValue`) and updates the min and max values accordingly.

### Usage

To utilize the `MinMaxSliderDrawer`, apply the `MinMaxSliderAttribute` to a field of type `MinMaxSliderValue` in your MonoBehaviour or ScriptableObject. The custom property drawer will automatically handle the rendering of the slider and value fields in the Unity Inspector.

```csharp
using UnityEngine;
using Strangeman.Utils.Attributes;

public class ExampleComponent : MonoBehaviour
{
    [MinMaxSlider(0f, 100f)]
    public MinMaxSliderValue sliderValues;
}
```


### Additional Information

For further details on creating and using custom property drawers in Unity, refer to the [Unity Property Drawer Documentation](https://docs.unity3d.com/Manual/editor-PropertyDrawers.html).