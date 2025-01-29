To create Signs using Oblivion, follow these steps.  
Your dependency on Oblivion should be BEFORE.

1. Register a WoodType for your sign with your preferred BlockSetType:
```java
public static final WoodType EXAMPLE = WoodType.register(new WoodType(MOD_ID + ":example", BlockSetType.OAK));
```

2. In your ClientModEvents (or similar), add this WoodType for rendering:
```java
@SubscribeEvent
public static void onClientSetup(FMLClientSetupEvent event){
  event.enqueueWork(() -> {
                Sheets.addWoodType(EXAMPLE);
            });
}
```

3. Register your blocks as normal (DeferredRegister+RegistryObject), using the provided Oblivion{Type}SignBlock classes, passing your WoodType.  
And register items as normal with the vanilla SignItem and HangingSignItem classes.

4. Add your textures to `assets/mod_id/textures/entity/signs/`, `assets/mod_id/textures/entity/signs/hanging/`, and `assets/mod_id/textures/gui/hanging_signs/` each just the name of your WoodType, i.e. example.png

5. Create blockstates for every block:
```json
example_sign and example_wall_sign:
{
  "variants": {
    "": {
      "model": "mod_id:block/example_sign"
    }
  }
}
example_hanging_sign and example_wall_hanging_sign:
{
  "variants": {
    "": {
      "model": "mod_id:block/example_hanging_sign"
    }
  }
}
```
and block models for `example_sign` and `example_hanging_sign`:
```json
{
  "textures": {
    "particle": "mod_id:block/example_texture"
  }
}
```
For texture, vanilla uses planks for normal signs, and stripped logs for hanging signs, except for bamboo where it still uses planks.