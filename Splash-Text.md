# Splash Text
SM:R adds a Splash Text system that can automatically be applied to any mod menu logo. It automatically adds its own splash texts based on localization keys.

## Adding Splash Texts (automatically)
Splash Texts are automatically registered if their key contains `".Splashes."`. A valid key would be something like `"Mods.SteviesModRedux.Splashes.Example"`. (Keep in mind that mod-registered localization is automatically prefixed with `Mods.{ModName}.`!)

## Adding Splash Texts (`Mod.Call()`)
If you want to add a Splash Text manually, you can add any `ModTranslation` instance:
```cs
if (ModLoader.TryGetMod("SteviesModRedux", out Mod reduxMod)
{
    reduxMod.Call("AddSplashText", yourModTransInstance);
}
```

Documentation needed: removing splash texts