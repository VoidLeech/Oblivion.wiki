To create Boats using Oblivion, follow these steps.  

1. Create an Enum containing your wood types. This enum should implement OblivionBoatType AND call `initOBT()` in its constructor:

```java
public enum ExampleBoatType implements OblivionBoatType {

  // Fabric: Important that you do not simplify the lamdba for the boat item away. You need the BoatType in the item definition, and also the item supplier in the BoatType definition. Simplifying it away means that this definition would have the supplier be null.
  EXAMPLE_1(YourBlocks.EXAMPLE_1_PLANKS, "example_1", () -> YourItems.EXAMPLE_1_RAFT.get(), () -> YourItems.EXAMPLE_1_CHEST_RAFT.get(), true),
  EXAMPLE_2(YourBlocks.EXAMPLE_2_PLANKS, "example_2", () -> YourItems.EXAMPLE_2_BOAT.get(), () -> YourItems.EXAMPLE_2_CHEST_BOAT.get(), false);

  private final String name;
  private final Supplier<? extends OblivionBoatItem> boat;
  private final Supplier<? extends OblivionBoatItem> chestBoat;
  private final boolean usesRaftModel;
  private final boolean fireResistant;
  private final Supplier<? extends Block> planks;

  ExampleBoatType(Supplier<? extends Block> planks, String name, Supplier<? extends OblivionBoatItem> boat, Supplier<? extends OblivionBoatItem> chestBoat, boolean usesRaftModel, boolean fireResistant) {
      this.name = name;
      this.boat = boat;
      this.chestBoat = chestBoat;
      this.planks = planks;
      this.usesRaftModel = usesRaftModel;
      this.fireResistant = fireResistant;
      initOBT();
  }

  @Override
  public String getName() {
      return name;
  }

  @Override
  public String getNamespace() {
      return MOD_ID;
  }

  @Override
  public Item getBoat() {
      return boat.get();
  }

  @Override
  public Item getChestBoat() {
      return chestBoat.get();
  }

  // Optional, default false
  @Override
  public boolean usesRaftModel() {
      return usesRaftModel;
  }

  // Optional, default false
  @Override
  public boolean fireResistant() {
      return fireResistant;
  }

  @Override
  public Block getPlanks() {
      return planks.get();
  }
}
```

2. On the Client side only, create ModelLayers for your wood types:
```java
public class ExampleModelLayers {
  public static final ModelLayerLocation EXAMPLE_1_RAFT_LAYER = new ModelLayerLocation(
              new ResourceLocation(MOD_ID, "boat/example_1"), "main");
  public static final ModelLayerLocation EXAMPLE_1_CHEST_RAFT_LAYER = new ModelLayerLocation(
              new ResourceLocation(MOD_ID, "chest_boat/example_1"), "main");
  public static final ModelLayerLocation EXAMPLE_2_BOAT_LAYER = new ModelLayerLocation(
              new ResourceLocation(MOD_ID, "boat/example_2"), "main");
  public static final ModelLayerLocation EXAMPLE_2_CHEST_BOAT_LAYER = new ModelLayerLocation(
              new ResourceLocation(MOD_ID, "chest_boat/example_2"), "main");
}
```

3. Register your items as you normally would on your platform, using the provided OblivionBoatItem class, passing an enum entry from your OblivionBoatType.

4. In your Client Initialization code, register your enum with Oblivion:
```java
// Forge
@SubscribeEvent // Or add as listener on the Mod bus
public static void onClientSetup(FMLClientSetupEvent event)
{
    OblivionBoatRenderer.registerBoatResources(ExampleBoatType.class, MOD_ID);
}

// Fabric
public void onInitializeClient()
{
    OblivionBoatRenderer.registerBoatResources(ExampleBoatType.class, MOD_ID);
}
```

5. In your Client Initialization code, register the models, using Raft(Chest)Model for any wood types you've declared to use the Raft model, and Boat(Chest)Model otherwise:
```java
// Forge
@SubscribeEvent // Or add as listener on the Mod bus
public static void registerModelLayers(EntityRenderersEvent.RegisterLayerDefinitions event)
{
    event.registerLayerDefinition(ExampleModelLayers.EXAMPLE_1_RAFT_LAYER, RaftModel::createBodyModel);
    event.registerLayerDefinition(ExampleModelLayers.EXAMPLE_1_CHEST_RAFT_LAYER, ChestRaftModel::createBodyModel);
    event.registerLayerDefinition(ExampleModelLayers.EXAMPLE_2_BOAT_LAYER, BoatModel::createBodyModel);
    event.registerLayerDefinition(ExampleModelLayers.EXAMPLE_2_CHEST_BOAT_LAYER, ChestBoatModel::createBodyModel);
}

// Fabric
public void onInitializeClient()
{
    EntityModelLayerRegistry.registerModelLayer(ExampleModelLayers.EXAMPLE_1_RAFT_LAYER, RaftModel::createBodyModel);
    EntityModelLayerRegistry.registerModelLayer(ExampleModelLayers.EXAMPLE_1_CHEST_RAFT_LAYER, ChestRaftModel::createBodyModel);
    EntityModelLayerRegistry.registerModelLayer(ExampleModelLayers.EXAMPLE_2_BOAT_LAYER, BoatModel::createBodyModel);
    EntityModelLayerRegistry.registerModelLayer(ExampleModelLayers.EXAMPLE_2_CHEST_BOAT_LAYER, ChestBoatModel::createBodyModel);
}
```

6. Add your textures to `assets/mod_id/textures/entity/boat/` and `assets/mod_id/textures/entity/chest_boat/`, each just the name of your wood as defined in your enum, i.e. example_1.png.