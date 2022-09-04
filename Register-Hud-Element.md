## Call Register Function:
> call in Client Setup event to be safe

> ### register arguments
> 1. [HudElementType](https://github.com/LordAnaku/Anaku_Status_Bars_Forge/wiki/Create-Hud-Element#create-bar).
> 2. Class that implements IHudElement

```java
    @Mod.EventBusSubscriber(modid = MOD_ID, bus = Mod.EventBusSubscriber.Bus.MOD)
    public static class ClientModEvents {

        @SubscribeEvent
        public static void onClientSetup(FMLClientSetupEvent event) {
            // Some client setup code
            RenderHudFunctions.registerModHudElement(ManaBarElement.MANA, new ManaBarElement());
        }
    }
```