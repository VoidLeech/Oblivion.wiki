To create Signs using Oblivion, follow these steps.  

1. Register a WoodType for your sign with your preferred BlockSetType:
```java
public static final WoodType EXAMPLE = WoodType.register(new WoodType(MOD_ID + ":example", BlockSetType.OAK));
```

2. In your Client Initialization code, add your wood type for rendering:
```java
// Forge
@SubscribeEvent // Or add as listener on the Mod bus
public static void onClientSetup(FMLClientSetupEvent event)
{
  event.enqueueWork(() -> {
                Sheets.addWoodType(EXAMPLE);
            });
}
// Fabric
public void onInitializeClient()
{
  Sheets.SIGN_MATERIALS.put(EXAMPLE, Sheets.createSignMaterial(EXAMPLE));
  Sheets.HANGING_SIGN_MATERIALS.put(EXAMPLE, Sheets.createHangingSignMaterial(EXAMPLE));
}
```

3. Register your blocks as you normally would on your platform, using the provided Oblivion{Type}SignBlock classes, passing your WoodType.  
And register items as normal with the vanilla SignItem and HangingSignItem classes.

4. Add your textures to `assets/mod_id/textures/entity/signs/`, `assets/mod_id/textures/entity/signs/hanging/`, and `assets/mod_id/textures/gui/hanging_signs/` each just the name of your WoodType, i.e. example.png

5. Create blockstate jsons for every block:  
`assets/mod_id/blockstates/example_sign` and `assets/mod_id/blockstates/example_wall_sign`:
```json
{
  "variants": {
    "": {
      "model": "mod_id:block/example_sign"
    }
  }
}
```

5. `assets/mod_id/blockstates/example_hanging_sign` and `assets/mod_id/blockstates/example_wall_hanging_sign`:

```json
{
  "variants": {
    "": {
      "model": "mod_id:block/example_hanging_sign"
    }
  }
}
```
6. Create block model jsons for `assets/mod_id/models/block/example_sign` and `assets/mod_id/models/block/example_hanging_sign`:
```json
{
  "textures": {
    "particle": "mod_id:block/example_texture"
  }
}
```
For texture, vanilla uses planks for normal signs, and stripped logs for hanging signs, except for bamboo where it still uses planks.