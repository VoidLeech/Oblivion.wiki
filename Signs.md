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

4. Register your blocks to the block entities, for example in YourBlocks.register(...) or similar:
```java
public static void register(IEventBus modEventBus){
  BLOCKS.register(modEventBus);
  OblivionBlockEntities.addSign(EXAMPLE_STANDING_SIGN::get, EXAMPLE_WALL_SIGN::get, EXAMPLE_HANGING_SIGN::get, EXAMPLE_WALL_HANGING_SIGN::get);
}
```

5. Add your textures to `assets/mod_id/textures/entity/signs` and `assets/mod_id/textures/entity/signs/hanging`, each just the name of your WoodType, i.e. example.png