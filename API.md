# Easy NPC API Documentation 🛠️

Easy NPC exposes reusable APIs for variant handling, textures, and custom model rendering.

## Main Entry Points

- [Variant System API](API-Variant-System)
- [Custom Model Layer API](API-Custom-Models)

## Design Goals

The current public API focuses on:

- automatic sync through existing Easy NPC data systems
- reusable renderer helpers
- configuration objects instead of ad-hoc flags

## Main Packages

- `de.markusbordihn.easynpc.api.skin`
- `de.markusbordihn.easynpc.api.model`
- `de.markusbordihn.easynpc.client.renderer.entity`
- `de.markusbordihn.easynpc.entity.easynpc.data`

## Variant Example

`VariantDataCapable` is implemented on the entity type, not on the variant enum type.

```java
public class PigCompanion extends Pig
    implements EasyNPC<PigCompanion>, VariantDataCapable<PigCompanion> {

  @Override
  public void defineSynchedData() {
    super.defineSynchedData();
    defineSynchedVariantData();
  }

  @Override
  public PigCompanionVariant[] getSkinVariantTypes() {
    return PigCompanionVariant.values();
  }

  @Override
  public PigCompanionVariant getDefaultSkinVariantType() {
    return PigCompanionVariant.WHITE;
  }

  @Override
  public PigCompanionVariant getSkinVariantType(String name) {
    return PigCompanionVariant.valueOf(name);
  }
}
```

The corresponding variant enum typically implements `VariantTexture`:

```java
public enum PigCompanionVariant implements VariantTexture {
  WHITE("white"),
  BROWN("brown"),
  BLACK("black");

  private final ResourceLocation textureLocation;

  PigCompanionVariant(String name) {
    this.textureLocation =
        new ResourceLocation("yourmod", "textures/entity/pig_companion/" + name + ".png");
  }

  @Override
  public ResourceLocation getTextureLocation() {
    return textureLocation;
  }
}
```

## Renderer Example

`EasyNPCEntityRenderer` provides the texture selection helpers used by the built-in renderers.

```java
public class PigCompanionRenderer extends PigRenderer implements EasyNPCEntityRenderer {

  public PigCompanionRenderer(EntityRendererProvider.Context context) {
    super(context);
  }

  @Override
  public ResourceLocation getTextureLocation(Pig entity) {
    return getTextureLocationWithConfig(entity);
  }

  @Override
  public ResourceLocation getDefaultTexture() {
    return PigCompanionVariant.WHITE.getTextureLocation();
  }
}
```

## Custom Model Example

The custom-model API is useful when you want to keep the vanilla renderer behavior but add or
replace geometry:

```java
public class ArmoredPigRenderer extends PigRawRenderer {

  public ArmoredPigRenderer(EntityRendererProvider.Context context) {
    super(
        context,
        OriginalModelConfig.DEFAULT,
        CustomModelConfig.overlayUseEntityTexture(MyModModelLayers.ARMORED_PIG));
  }
}
```

This keeps the original pig model and adds an extra baked model layer on top of it.

## Model Configuration

The current API uses configuration objects for original and custom models:

```java
OriginalModelConfig.DEFAULT
OriginalModelConfig.withHidden()
OriginalModelConfig.withTexture(texture)
OriginalModelConfig.withVariantTexture()
OriginalModelConfig.withEntityTexture()

CustomModelConfig.overlay(layer, texture)
CustomModelConfig.overlayUseEntityTexture(layer)
CustomModelConfig.overlayUseVariantTexture(layer)
CustomModelConfig.replacement(layer, texture)
CustomModelConfig.replacementUseEntityTexture(layer)
CustomModelConfig.replacementUseVariantTexture(layer)
```

See the dedicated API pages for the full details.
