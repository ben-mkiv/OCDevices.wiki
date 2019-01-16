## FlatScreen Panel

acts like Tier 3 Screen (Resolution/Color Depth/Multiblock support and can be dyed)

_Note: Touchscreen Support might be inaccurate at this point, but will probably be fixed in later releases_

![](https://i.imgur.com/3F73Fcm.png)

Recipe
* 4x Piston
* 4x Iron
* 1x Screen Tier 3

### Methods
`component.screen.setDepth(int:depth [, String:side)`

sets the side depth (all if no side is provided as argument)

depth can be any value from 0 - 32

valid sides are `top`, `left`, `right`, `bottom`, `all`


`component.screen.setOpacity([boolean:opaque])` or `component.screen.setOpacity([integer:opacity])`

sets screen to transparent if argument is `false` or opaque for `true` or no argument, also accepts int values from 0-100 to set a screen tint