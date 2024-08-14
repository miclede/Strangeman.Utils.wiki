# SceneField

The SceneField class simplifies referencing and managing scene objects directly within the Unity Inspector. It eliminates the need for string-based scene object references, which Unity typically enforces, and provides a more robust way to manage these references. The implicit operator allows for the SceneField itself to be used as a argument for `SceneManager.LoadSceneAsync()` or other similar string related scene operations.

## Class Definition
```csharp
namespace Strangeman.Utils
{
    [System.Serializable]
    public class SceneField
    { ... }
}
```

## Fields

- **`_sceneAsset`** (`Object`): A private reference to the scene asset, used only in the Unity Editor.
- **`_sceneName`** (`string`): A private string storing the name of the scene, automatically populated from the scene asset.

## Properties

- **`SceneName`** (`string`): Provides read-only access to the scene's name.

## Operators

- **Implicit Conversion**: `public static implicit operator string(SceneField sceneField) => sceneField._sceneName;`
  
  Allows implicit conversion of a `SceneField` instance to its scene name as a string.

## Usage

Here's how to use the `SceneField` attribute in your script:

```csharp
using Strangeman.Utils.Attributes;
using UnityEngine;

public class Example : MonoBehaviour
{
    [SerializeField] SceneField _scene;

    private void Start()
    {
        if (_scene != null)
        {
            Debug.Log($"Loading Scene: {_scene}");
            LoadScene();
        }
    }

    private void LoadScene()
    {
       SceneManager.LoadSceneAsync(_scene);
    }
}
```

## Additional Information
* SceneField is particularly useful for editors and tools where scene management is frequent and direct scene object manipulation is necessary.
* SceneField improves code maintainability by avoiding magic strings for scene names and directly linking scene objects in the Inspector.

For further details on Unity's serialization and the Object class, refer to the [Unity Scripting API documentation](https://docs.unity3d.com/ScriptReference/).

## See Also

- [SceneFieldPropertyDrawer](https://github.com/miclede/Strangeman.Utils/wiki/SceneFieldPropertyDrawer) - uses a property drawer.
- [Unity Scene Management](https://docs.unity3d.com/Manual/SceneManagement.html) - Overview of scene management in Unity.
- [SerializeField Attribute](https://docs.unity3d.com/ScriptReference/SerializeField.html) - Controls the serialization of private fields in Unity.