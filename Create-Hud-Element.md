> ## You will need:
> * Implement HudElements class.
> * A boolean variable to store what side of hud the bar will render.
> * An int for every progress bar included in your element.
> * (optional) Your own custom textures.

---

## Create bar:
> New hud elements are created with a HudElementType to store default values and element ID
>
> ### HudElementType Arguments:
> * Element ID.
> * Render Boolean.
> * Render Side Boolean. (true = left)
> * Render Icon Boolean.
> * Render Text Boolean. (false by default for vanilla elements)
> * Color hex value.
> * Alpha float value.

```java
    public static final HudElementType MANA = new HudElementType("mana", true, true, true, false,0x007FFF, 1);
    private boolean renderSide = MANA.shouldRender();
```

---

## Render Bar:

```java
    @Override
    public void renderBar(PoseStack poseStack) {
        RenderHudFunctions.drawDefaultBar(poseStack, getSide(), RenderHudHelper.getPosYMod(getSide()), TextureRecords.DEFAULT_BAR);
        RenderHudFunctions.drawProgressBar(poseStack, getSide(), RenderHudHelper.getPosYMod(getSide()), TextureRecords.PROGRESS_BAR, getProgress(),
                Settings.colorSettings.get(MANA.name()), Settings.alphaSettings.get(MANA.name()));
    }
```

---

## Render Icon:

```java
    @Override
    public void renderIcon(PoseStack poseStack) {
        RenderHudFunctions.drawIcon(poseStack, getSide(), RenderHudHelper.getPosYMod(getSide()), ManaBarDemoCore.MANA_ICON, 81);
    }
```

---

## Render Text:

```java
    @Override
    public void renderText(PoseStack poseStack) {
        RenderHudFunctions.drawText(poseStack, "test", getSide(), shouldRenderIcon(), RenderHudHelper.getPosYMod(getSide()), Settings.textColorSettings.get(MANA.name()), 81);
    }
```

---

## Get/Set Render Side:

```java
    // True = right : False = left

    @Override
    public boolean getSide() {
        return renderSide;
    }

    @Override
    public HudElements setSide(boolean side) {
        this.renderSide = side;
        return this;
    }
```

---

## Should Render Booleans:

```java
    @Override
    public boolean shouldRender() {
        return Settings.shouldRenderSettings.get(MANA.name());
    }

    @Override
    public boolean shouldRenderIcon() {
        return shouldRender() && Settings.shouldRenderIconSettings.get(MANA.name());
    }

    @Override
    public boolean shouldRenderText() { 
        return shouldRender() && Settings.shouldRenderTextSettings.get(MANA.name()); 
    }
```

---

## Hud Element Settings:

```java
    @Override
    public void registerSettings(ConfigCategory mainCategory, ConfigCategory iconCategory, ConfigCategory textCategory, ConfigCategory colorCategory, ConfigCategory textColorSettings, ConfigCategory alphaCategory, ConfigEntryBuilder builder) {
        BooleanListEntry shouldRender = builder.startBooleanToggle(Component.translatable("option.mana_bar_demo_forge.should_render_mana"), Settings.shouldRenderSettings.get(MANA.name()))
                .setDefaultValue(MANA.shouldRender())
                .setSaveConsumer(value -> Settings.shouldRenderSettings.replace(MANA.name(), value))
                .build();
        mainCategory.addEntry(shouldRender);

        BooleanListEntry shouldRenderIcon = builder.startBooleanToggle(Component.translatable("option.mana_bar_demo_forge.should_render_mana_icon"), Settings.shouldRenderIconSettings.get(MANA.name()))
                .setDefaultValue(MANA.shouldRenderIcon())
                .setSaveConsumer(value -> Settings.shouldRenderIconSettings.replace(MANA.name(), value))
                .build();
        iconCategory.addEntry(shouldRenderIcon);

        BooleanListEntry shouldRenderText = builder.startBooleanToggle(Component.translatable("option.mana_bar_demo_forge.should_render_mana_text"), Settings.shouldRenderTextSettings.get(MANA.name()))
                .setDefaultValue(MANA.shouldRenderText())
                .setSaveConsumer(value -> Settings.shouldRenderTextSettings.replace(MANA.name(), value))
                .build();
        textCategory.addEntry(shouldRenderText);

        ColorEntry colorMana = builder.startColorField(Component.translatable("option.mana_bar_demo_forge.color_mana"), Settings.colorSettings.get(MANA.name()))
                .setDefaultValue(MANA.color())
                .setSaveConsumer(value -> Settings.colorSettings.replace(MANA.name(), value))
                .build();
        colorCategory.addEntry(colorMana);

        ColorEntry textColorMana = builder.startColorField(Component.translatable("option.mana_bar_demo_forge.text_color_mana"), Settings.textColorSettings.get(MANA.name()))
                .setDefaultValue(MANA.color())
                .setSaveConsumer(value -> Settings.textColorSettings.replace(MANA.name(), value))
                .build();
        textColorSettings.addEntry(textColorMana);

        FloatListEntry alphaMana = builder.startFloatField(Component.translatable("option.mana_bar_demo_forge.alpha_mana"), Settings.alphaSettings.get(MANA.name()))
                .setDefaultValue(MANA.alpha())
                .setMin(0.0f)
                .setMax(1.0f)
                .setSaveConsumer(newValue -> Settings.alphaSettings.replace(MANA.name(), newValue))
                .build();
        alphaCategory.addEntry(alphaMana);
    }
```
### [More Info on settings format here!](https://shedaniel.gitbook.io/cloth-config/)

---

## Hud Element ID:

```java
    @Override
    public String name() {
        return MANA.name();
    }
```

---

## Any Code needed to set progress:

```java
    // This is an example to check if rendering is working correctly, set this to whatever math you need to get progress value float between 0 and 1.

    private int getProgress() {
        float mana = 10f;
        float maxMana = 20f;
        float ratio = Math.min(1, Math.max(0, mana / maxMana));
        int maxProgress = 81;
        return (int) Math.min(maxProgress, Math.ceil(ratio * maxProgress));
    }
```

---

## Setup New Texture:

```java
    /* * Set Identifier to new texture path * */
    public static final ResourceLocation NEW_TEXTURES = new ResourceLocation(MOD_ID, "textures/gui/mana_hud_element.png");
    /* * Create new TextureRecord * */
    public static final TextureRecord MANA_ICON = new TextureRecord(NEW_TEXTURES, 99, 0, 9, 9, 256, 256);
```
> ### New TextureRecord arguments
> 1. New Texture.
> 2. Start of element on horizontal plane (left to right).
> 3. start of element on virtical plane (top to bottom).
> 4. Width of element.
> 5. Height of element.
> 6. Width of texture.
> 7. height of texture.
