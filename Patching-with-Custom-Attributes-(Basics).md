In QMM 3.0, a set of custom attributes was added that can simplify how you set up your mod initialization.

These custom attributes are `[QModCore]`, which decorates your main patching class,  
and `[QModPatch]` which decorates your main initialization method.  

To access these in your code, your mod will need a DLL reference to `QModInstaller.dll`.  
The custom attributes can be found under the `QModManager.API.ModLoading` namespace.


See this example
```CS
// Include this namespace to simplify the code below
using QModManager.API.ModLoading;

namespace MyMod
{
    // Your main patching class must have the QModCore attribute (and must be public)
    [QModCore]
    public static class MyInitializerClass
    {
        // Your patching method must have the QModPatch attribute (and must be public)
        [QModPatch]
        public static void MyInitializationMethod()
        {
            // Add your patching code here
        }
    }
}
```

If you have these, then your `mod.json` file does not need to provide any more information than what you see here.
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