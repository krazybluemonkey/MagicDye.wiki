Color Modifiers are a kind of second layer to dye interaction I came up with to mirror the functionality of something like Shifting Rainbow Acid Dye from Dye Hard. At it's core it is a function that programmatically changes color application of a Magic Dye. to add one, you use a mod call. This is an example using Shifting Rainbow Dye from Magic Dye: Supplementaries :
```
namespace MagicDyeSupplementaries.ColorModifiers
{
    public class ShiftingRainbowColorModifier : ModSystem
    {
        public override void PostSetupContent()
        {
            if (ModLoader.TryGetMod("MagicDye", out Mod mod) && !Main.dedServ)
            {
                mod.Call(new object[4]
                {
                    "AddColorMod",
                    "Shifting Rainbow",
                    ModContent.ItemType<ShiftingRainbowDye>(),
                    ModifyColor
                });
            }
        }

        public static (Vector3 primaryColor, Vector3 secondaryColor, float saturation, float opacity) ModifyColor(Entity entity, Vector3 primaryColor, Vector3 secondaryColor, float saturation, float opacity)
        {
            Vector3 rainbowVector = Main.DiscoColor.ToVector3();

            return (rainbowVector + primaryColor, rainbowVector + secondaryColor, saturation, opacity);
        }
    }
}
```

let's break it down a bit:
```
mod.Call(new object[4]
{
    "AddColorMod",
    "Shifting Rainbow",
    ModContent.ItemType<ShiftingRainbowDye>(),
    ModifyColor
});
```
* `"AddColorMod"` is the mod.Call to Magic Dye.
* `"Shifting Rainbow"` is the name that should appear in the Color Modifier lists of Magic Dye or the name the template uses when copied out.
* `ModContent.ItemType<ShiftingRainbowDye>()` is the item this modifier is associated with. Currently is is required. 
* `ModifyColor` is the function called on to modify colors. It doesn't need to be called `ModifyColor` but it does need to be structured the same as seen.

Hopefully this helps should you want to add your own Color Modifiers. for the exact code used, see [ShiftingRainbowColorModifier.cs](https://github.com/krazybluemonkey/MagicDye/blob/main/MagicDyeSupplementaries/ColorModifiers/ShiftingRainbowColorModifier.cs)
 


