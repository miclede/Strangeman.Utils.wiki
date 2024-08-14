# SceneFieldPropertyDrawer

The `SceneFieldPropertyDrawer` class provides a custom property drawer for the `SceneField` class. This drawer ensures that scene selection and name synchronization are handled correctly within the Unity Inspector.

## Class Definition
```csharp
namespace Strangeman.Editor
{
    [CustomPropertyDrawer(typeof(SceneField))]
    public class SceneFieldPropertyDrawer : PropertyDrawer
    { ... }
}
```

## Purpose
The SceneFieldPropertyDrawer class provides a custom Inspector view for SceneField properties. It ensures that scene selection is handled through a SceneAsset field and keeps the scene name in sync with the selected asset.

## Usage
The Property drawer is in effect for any serialized SceneField within the Unity Inspector, there is no additional usage direction.

## Additional Information
* This property drawer leverages Unity's PropertyDrawer system to customize how SceneField properties are displayed and edited in the Inspector.
* For more information on creating custom property drawers, refer to the [Unity Property Drawer documentation](https://docs.unity3d.com/Manual/editor-PropertyDrawers.html).
