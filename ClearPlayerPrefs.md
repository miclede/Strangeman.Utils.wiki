# ClearPlayerPrefs

The `ClearPlayerPrefs` class provides an editor utility to clear all player preferences from the Unity Editor. This tool is accessible via the Unity Editor's Tools menu and can be used to reset player preferences during development or testing.

## Class Definition
```csharp
namespace Strangeman.Editor
{
    public static class ClearPlayerPrefs
    {
        [MenuItem("Tools/Strangeman/Clear Player Prefs")]
        public static void ClearAllPlayerPrefs()
        { ... }
    }
}
```

## Functionality

### ClearAllPlayerPrefs

- **Description:** Clears all player preferences and saves the changes. This method is accessible from the Unity Editor's Tools menu.
- **Attribute:** `[MenuItem("Tools/Strangeman/Clear Player Prefs")]` - Registers the method in the Unity Editor's menu for easy access.
- **Behavior:**
  - Deletes all player preferences using `PlayerPrefs.DeleteAll()`.
  - Saves the changes using `PlayerPrefs.Save()`.
  - Logs a confirmation message to the Unity console.

## Usage

To use the `ClearPlayerPrefs` functionality, select the "Clear Player Prefs" option from the Tools menu in the Unity Editor. This action will clear all player preferences and save the changes.

## Additional Information

- **Editor Utility:** This class provides a utility for managing player preferences during development.
- **Integration:** The tool is accessible from the Unity Editor’s menu, under "Tools/Strangeman/Clear Player Prefs."

## See Also

- [Unity PlayerPrefs Documentation](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html)
- [Unity MenuItem Attribute Documentation](https://docs.unity3d.com/ScriptReference/MenuItem.html)
- [Unity Debug Class Documentation](https://docs.unity3d.com/ScriptReference/Debug.html)
