### When creating mods, you can use various libraries, such as libraries shipped by QModManager, libraries which you ship with your mod, or even other mod DLLs.

## Common Libraries

- [`0Harmony.dll`](https://harmony.pardeike.net)
  - Shipped by QModManager, can be found in the `BepInEx\core` folder.
  - This library can be used to patch methods at runtime and change their code. 
  - You should **not** distribute your own version of this library with your mod! Just reference it in your project as usual and QModManager takes care of the rest.
  - _**NOTE:** The version of Harmony shipped with QModManager is [HarmonyX](https://github.com/BepInEx/HarmonyX/), a fork of Harmony 2. For the specific differences between HarmonyX and Harmony 2, please [see the HarmonyX wiki](https://github.com/BepInEx/HarmonyX/wiki/Difference-between-Harmony-and-HarmonyX). For general usage, please [see the Harmony 2 docs](https://harmony.pardeike.net)._
- [`QModInstaller.dll`](https://github.com/SubnauticaModding/QModManager/tree/master/QModManager/API)
  - Shipped in `BepInEx\plugins\QModManager`
  - Reference this to gain access to [patching attributes](https://github.com/SubnauticaModding/QModManager/wiki/Basic-ModLoading-Setup-(Basics)), and [cross-mod services](https://github.com/SubnauticaModding/QModManager/wiki/Get-mod-status-info-at-runtime-using-QModServices), and more
- [`SMLHelper.dll`](https://github.com/SubnauticaModding/SMLHelper/wiki)
  - Needs to be downloaded from NexusMods (See [Subnautica](https://www.nexusmods.com/subnautica/mods/113) or [Below Zero](https://www.nexusmods.com/subnauticabelowzero/mods/34) Nexus pages)
  - This library can be used to modify various things in the game, such as adding new items. We highly suggest you use it.
- `Assembly-CSharp.dll`, `Assembly-CSharp-firstpass.dll`, and all the many `Unity` .dll files
  - You'll find these in `Subnautica_Data\Managed`.
  - `Assembly-CSharp.dll` contains most of the core game code. You'll only need `Assembly-CSharp-firstpass.dll` occasionally.
  - And don't forget the many Unity dll files that are the the main core on which the game is built.