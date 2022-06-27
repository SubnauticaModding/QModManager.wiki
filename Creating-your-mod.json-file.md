
#### To support your mod for the QMods system, you need to learn how the `mod.json` file works. 

The `mod.json` file needs to provide the minimum following information.
```JS
{
  "Id": "MyMod",
  "DisplayName": "My Mod",
  "Author": "My Name",
  "Version": "1.0",
  "Enable": true,
  "Game": "Subnautica",
  "AssemblyName": "MyMod.dll"
}
```

#### The following are the keys that the mod.json can contain and what they are used for in QModManager:
---

- `Id`: Your unique mod id. Can only contain alphanumeric characters and underscores.  
_(required)_  
Type: `string`  
Example: `"BestMod"`

- `DisplayName`: The display name of your mod. Just like the mod id, but it can contain any type of characters.  
_(required)_  
Type: `string`  
Example: `"Best Mod"` 

- `Author`: Your username. Should be the same across all your mods. Can contain any type of characters.  
_(required)_  
Type: `string`  
Example: `"Awesome Guy"`

- `Version`: The mod version. This needs to be updated every time your mod gets updated (please update it).  
_(required)_  
Type: `string`  
Example: `"1.0.0"`

- `Dependencies`: Other mods that your mod needs. If a dependency is not found, the mod isn't loaded.  
_(optional, defaults to `[]`)_  
Type: `string[]`  
Example: `[ "DependencyModID" ]`

- `VersionDependencies`: Just like `Dependencies`, but you can specify a version range for the needed mods.  
_(optional, default to `{}`)_  
Type: `Dictionary<string, string>`  
Example: `{ "SMLHelper": "2.0", "AnotherVeryImportantMod": "1.2.3" }`  
**Note that the version you specify here will be treated as the new "minimum required version".**  
If the dependency mod is out of date, QModManager won't load this one.

- `LoadBefore`: Specify mods that will be loaded after your mod. If a mod in this list isn't found, it is simply ignored.  
_(optional, defaults to `[]`)_  
Type: `string[]`  
Example: `[ "AModID", "SomeOtherModID" ]`

- `LoadAfter`: Specify mods that will be loaded before your mod. If a mod in this list isn't found, it is simply ignored.  
_(optional, defaults to `[]`)_  
Type: `string[]`  
Example: `[ "AnotherModID" ]`

- `Enable`: Whether or not to enable the mod.  
_(optional, defaults to `true`)_  
Type: `bool`  
Example: `true`

- `Game`: The game that this mod is for. Can be `"Subnautica"`, `"BelowZero"`, or `"Both"`  
_(optional, defaults to `"Subnautica"`)_  
Type: `string`  
Example: `"Subnautica"`

- `AssemblyName`: The name of the DLL file which contains the mod.  
_(required)_  
Type: `string`  
Example: `"BestMod.dll"`

- `NitroxCompat`: Whether or not this mod should be loaded when Nitrox is present.  
_(optional, defaults to `false`)_  
Type: `boolean`  
Example: `true`  
**Note: Nitrox compatibility was added in 4.3**

- `EntryMethod`: The method which is called to load the mod. The method must be public, static, and have no parameters.  
Type: `string`  
Example: `"BestMod.QMod.Patch"`  
**Note: This is no longer required.**   
See [Basic Mod Loading Setup](Basic-ModLoading-Setup-(Basics)) for details on how you can identify your patching method without setting it in the manifest file.

#### The final result with all of it would look something like this:

```JS
{
  "Id": "BestMod",
  "DisplayName": "Best Mod",
  "Author": "Awesome Guy",
  "Version": "1.0.0",
  "Dependencies": [ "DependencyModID" ],
  "VersionDependencies": { 
    "SMLHelper": "2.0", 
    "AnotherVeryImportantMod": "1.2.3" 
  },
  "LoadBefore": [ "AModID", "SomeOtherModID" ],
  "LoadAfter": [ "AnotherModID" ],
  "Enable": true,
  "Game": "Subnautica",
  "AssemblyName": "BestMod.dll",
  "NitroxCompat": true
}
```

_Please note that you need to add commas after each value except the last one. If you get a "mod.json deserialization failed" error, check the `mod.json` file on an online json validator._

___


For additional integration with [Version Checker](https://www.nexusmods.com/subnautica/mods/467) and [QMod SAM](https://www.nexusmods.com/subnautica/mods/262), visit the following:
- [VersionChecker Wiki](https://github.com/tobeyStraitjacket/VersionChecker/wiki)
- [Nexus ID for mod.json User Guide](https://github.com/ccgould/FCStudios_SubnauticaMods/wiki/Nexus-ID-for-mod.json---User-Guide)