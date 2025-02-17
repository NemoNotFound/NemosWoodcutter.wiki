# Data Generation
## Fabric
I advise you to check out Fabric's documentation to learn how to generate recipes using data generation.
<br>

### Create an anonymous subclass of WoodcutterRecipeProvider
```
 @Override
    protected RecipeGenerator getRecipeGenerator(RegistryWrapper.WrapperLookup wrapperLookup, RecipeExporter recipeExporter) {
        return new WoodcutterRecipeProvider(wrapperLookup, recipeExporter) {
            @Override
            public void generate() {
                //generate recipes here
            }
        };
    }
```
<br>

### Create a custom RecipeProvider and extend the WoodcutterRecipeProvider
```
public class CustomWoodcuttingRecipeProvider extends WoodcutterRecipeProvider {

    public CustomWoodcuttingRecipeProvider(RegistryWrapper.WrapperLookup wrapperLookup, RecipeExporter recipeExporter) {
        super(wrapperLookup, recipeExporter);
    }

    @Override
    public void generate() {
        //generate recipes here
    }
}
```
Now you can add it to your RecipeProvider, which extends the FabricRecipeProvider:
```
@Override
    protected RecipeGenerator getRecipeGenerator(RegistryWrapper.WrapperLookup wrapperLookup, RecipeExporter recipeExporter) {
        return new CustomWoodcuttingRecipeProvider(wrapperLookup, recipeExporter);
    }
```
<br>

## NeoForge / Forge
I advise you to check out Forge's or NeoForge's documentation to learn how to generate recipes using data generation.
Make sure to extend the WoodcutterRecipeProvider.

Here is an example:
```
public class CustomWoodcuttingRecipeProvider extends WoodcutterRecipeProvider {

    public CustomWoodcuttingRecipeProvider (HolderLookup.Provider provider, RecipeOutput output) {
        super(provider, output);
    }

    public static class Runner extends RecipeProvider.Runner {

        public Runner(PackOutput output, CompletableFuture<HolderLookup.Provider> provider) {
            super(output, provider);
        }

        @Override
        protected @NotNull RecipeProvider createRecipeProvider(HolderLookup.@NotNull Provider provider, @NotNull RecipeOutput output) {
            return new CustomWoodcuttingRecipeProvider (provider, output);
        }

        @Override
        public @NotNull String getName() {
            return "...";
        }
    }

    @Override
    protected void buildRecipes() {
        //generate recipes here
    }
}
```
<br><br>

# Manually
Here is an example of a recipe JSON file:
```
{
  "type": "nemos_woodcutter:woodcutting",
  "ingredient": "minecraft:acacia_planks",
  "inputCount": 1,
  "result": {
    "count": 3,
    "id": "minecraft:acacia_sign"
  }
}
```