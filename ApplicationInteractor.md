# ApplicationInteractor

The `ApplicationInteractor` class manages application lifecycle events, specifically handling the application quit event. It provides methods to initiate the application quit process and triggers associated events. This will be expanded upon with more Application wrapping in the future.

## Class Definition
```csharp
namespace Strangeman.Utils.Application
{
    public class ApplicationInteractor : ScriptableObject
    { ... }
}
```

## Functionality

### StartApplicationQuit

- **Description:** Initiates the application quit process and triggers the `OnBeginApplicationQuit` event.
- **Behavior:**
  - Invokes the `OnBeginApplicationQuit` event if there are any subscribers.
  - Calls the `ApplicationQuit` method to handle the actual application quit operation.

### ApplicationQuit

- **Description:** Executes the application quit operation.
- **Behavior:** Calls `UnityEngine.Application.Quit()` to quit the application.

### Asset

- **Description:** Loads the `ApplicationInteractor` asset from the Resources folder.
- **Behavior:** 
  - Attempts to load the asset using `Resources.Load<ApplicationInteractor>`.
  - Throws a `NullReferenceException` if the asset is not found in the Resources folder.
- **Constant:** `k_applicationInteractionConfigName` - The name of the asset in the Resources folder.

## Usage

To use the `ApplicationInteractor` functionality:
1. Call `StartApplicationQuit` to begin the application quit process and trigger the event.
2. Access the `Asset` property to obtain the `ApplicationInteractor` instance loaded from the Resources folder.

## Additional Information

- **Event Handling:** The `OnBeginApplicationQuit` event allows for custom logic to be executed when the application starts quitting.
- **Asset Management:** The class ensures that the `ApplicationInteractor` asset is properly loaded from the Resources folder.

## See Also

- [Unity Application Class Documentation](https://docs.unity3d.com/ScriptReference/Application.html)
- [Unity ScriptableObject Documentation](https://docs.unity3d.com/ScriptReference/ScriptableObject.html)
- [Unity Resources Class Documentation](https://docs.unity3d.com/ScriptReference/Resources.html)
