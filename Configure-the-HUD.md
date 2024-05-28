Note that not all config entries are mentioned below.

- **Enable/Disable Overlay**<br/>
Config entry: `enableOverlay`<br/>
Controls the overall HUD bars, once disabled, almost all the config entries in this page no longer works.

- **Layout**<br/>
Config entry: `overlayLayoutStyle`<br/>
Can be cycled in game using F8 by default, will automatically turn `enabledOverlay` to `false` when cycled to `0`(Vanilla Overlay).

- **Text Size**<br/>
Config entry: `overlayTextScale`<br/>
Controls all texts in HUD, the default value of `1.0` should be fine while Force-Unicdoe enabled, and `0.75` is recommend for default font.

- **Customize the capacity of some bars**<br/>
Config entry: `fullFoodLevelValue`, `fullSaturationValue`, `fullExhaustionValue`, `fullArmorValue`, `fullArmorToughnessValue`<br/>
Values above are hardcoded to vanilla capacity, adjust them if you're using some mods or packs that changes the vanilla attribute capacity. 

- **Stacked Health Bar**<br/>
Config entry: `enableStackHealthBar`, `fullHealthValue`, `stackHealthBarColors`<br/>
Just like [Colorful Hearts](https://www.curseforge.com/minecraft/mc-mods/colorful-hearts), health value will be displayed as stacked colorful bars. capacity of one bar and bar colors can be customized.

- **Hide bars if their values is not been updated for a while**<br/>
Config entry: `hideUnchangingBarAfterSeconds`<br/>
Health, hunger and experience bar can not be hidden due to technical reasons, while other bars will be hidden if their values keeps same for seconds. Set this entry's value to `0`(default) will disable this feature.

- **Customize bar colors**<br/>
Values are ARGB color but expressed in decimal. For example, red(255, 0, 0) color with alpha of 255 should be 0xFFFF0000, and in demical it's -65536. You can use some tools to transfer hex colors into demical integers, e.g. Windows calculator(Remember to switch `QWORD` to `DWORD`).

- **Health bar blink and shake**<br/>
Config entry: `enableHealthBlink`, `enableFoodBlink`, `shakeHealthAndFoodWhileLow`<br/>
Designed to simulate the vanilla icon's blink and shake behaviors.

- **Absorption display**<br/>
Config entry: `displayAbsorptionMethod`, `displayAbsorptionDivMaxHealth`, `displayAbsorptionTextMethod`<br/>
`displayAbsorptionMethod`: 0: Absorption will be displayed together with health bar. 1: Absorption will be displayed half transparently on the health bar. 2: Absorption will be displayed as bounds. Note: Since the absorption value can be higher than the max health, an extra number will be displayed to indicate value of absorption.<br/>
`displayAbsorptionDivMaxHealth`: Whether to display the value of (absorption / max health). To avoid ambiguity, turn it to true if you hide the health text and don't display absorption bar together with health bar, or you may not be able to get correct absorption value.<br/>
`displayAbsorptionTextMethod`: 0: Absorption text will be displayed together with health text. for example: 15(+10)/20. 1: Absorption text will be displayed separately. for example: 10 15/20. Note: if 'displayHealthText' is false, absorption text will be disabled.

- **Vanilla hidden attributes and values**<br/>
Config entry: `displaySaturation`, `displayExhaustion`, `displayArmorToughness`<br/>
Saturation and exhaustion will be displayed together with hunger bar, and armor toughness will be displayed with armor bar. Note that hidden food values can only be displayed correctly on singleplayer world for vanilla Minecraft didn't sync them in most cases. To obtain correct values while playing on a server, This mod should also be added. For Paper servers, there's also a server side plugin to sync food values: (link)[https://www.spigotmc.org/resources/asteorbar.114684/]

- **Adjust the corner bar**<br/>
Config entry: `cornerBarLength`, `cornerHorizontalPadding`, `cornerVerticalPadding`, `forceRenderAtCorner`<br/>
Only take effects in corner layout style. By now air bar is always displayed above you hotbar, as it's an important status, set `forceRenderAtCorner` to `true` if you want all bars to be rendered at corners.
