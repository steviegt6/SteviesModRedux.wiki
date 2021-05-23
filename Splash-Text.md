# Splash Text
SM:R adds a Splash Text system that can automatically be applied to any mod menu logo. It randomly adds its own splash texts based on localization keys.

## Adding Splash Texts (automatically)
Splash Texts are automatically registered if their key contains `".Splashes."`. A valid key would be something like `"Mods.SteviesModRedux.Splashes.Example"`.

## Adding Splash Texts (`Mod.Call()`)
If you want to add a Splash Text manually, you can add the localization key as so (this must be a registered localization key):
```cs
if (ModLoader.TryGetMod("SteviesModRedux", out Mod reduxMod)
{
    reduxMod.Call("AddSplashText", yourKeyHere);
}
```

Documentation needed: removing splash texts