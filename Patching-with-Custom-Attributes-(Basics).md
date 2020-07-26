
Your mod must define at least one "patching" method.  
These are the methods that QModManager will invoke to get your mod running when the game loads.

These methods should preferably be part of a static class.  
**Patching methods must not have parameters**.
**The main patching class must be in a namespace**.

To access the Attributes required in your code, your mod will need a DLL reference to `QModInstaller.dll`.  
The custom attributes can be found under the `QModManager.API.ModLoading` namespace.


To designate your patching class you will need to assign it the `[QModCore]` attribute which will tell QMM look here to the patch. Your actual initialization method inside this class must be assigned the `[QModPatch]` attribute. This patch method is where you will make your calls to [SMLHelper](https://nexusmods.com/subnautica/mods/113) or patch methods using [Harmony](https://github.com/pardeike/Harmony), or any other set up your mod might require.

There are more attributes available however those are for more advanced use cases and are covered in the advanced section of this wiki instead.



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