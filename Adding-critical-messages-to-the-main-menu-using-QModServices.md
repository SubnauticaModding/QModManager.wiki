If you need to show some critical message from your mod to the player, you can use `AddCriticalMessage` method from `QModServices` under the `QModManager.API` namespace.

```cs
/// <summary>
/// Adds a critical message to the main menu.
/// Message will stay in the main menu and on the loading screen.
/// </summary>
/// <param name="msg">The message to add.</param>
/// <param name="size">The size of the text.</param>
/// <param name="color">The color of the text.</param>
/// <param name="autoformat">Whether or not to apply formatting tags to the message, or show it as it is.</param>
    void AddCriticalMessage(string msg,
                            int size = MainMenuMessages.defaultSize,
                            string color = MainMenuMessages.defaultColor,
                            bool autoformat = true);
```
Added messages will stay in the main menu and on the loading screen to minimize the chance that player will miss them.

Example:
```CS
using QModManager.API;

// ...

QModServices.Main.AddCriticalMessage("Something serious has happened !");
```
![main_menu](https://user-images.githubusercontent.com/53096970/82134121-e6536800-97fc-11ea-8546-af26b4a79859.jpg)