Note that not all config entries are mentioned below.

- **Enable/Disable health bar**<br/>
Config entry: `enableHealthBar`<br/>
Controls the overall entity bars, once disabled, almost all the config entries in this page no longer works. Can be switched by pressing `F10` in game.

- **Render conditions**<br/>
Config entry: `maxDistance`, `showOn***`<br/>
Just as described in entry name. The most disabled values are `showOnSelf`, `showOnFullHealthWithoutAbsorption` and `showOnFullHealthWithAbsorption`. Maybe not everyone agrees that it's necessary to show health value for entities with full health.

- **Bar appearance**<br/>
Config entries should all in the format of `healthBar***`.
`healthBarAlpha` will modify the alpha of other colors, by multiply. For example, with health color set to `0xAA008000` and `healthBarAlpha` of `180(0xB4)`, the new alpha value will be `0xAA*0xB4/0xFF=0x78`, then the health color will be modified to `0x78008000`.

- **Dynamic bar color**<br/>
Config entry: `healthBarHealthColorDynamic`, `healthBarHealthColorFull`, `healthBarHealthColorEmpty`<br/>
Instead of a constant value, health bar color will be dynamically calculated according to entity's current health rate.
