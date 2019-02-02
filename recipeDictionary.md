# Recipe Dictionary

![](https://i.imgur.com/2AV1d8x.png)

Recipe:
* 4x Iron Ingot
* 1x OpenComputers Disassembler
* 1x OpenComputers Texture Picker
* 1x OpenComputers Microchip Tier 3
* 1x OpenComputers PCB
* 1x OpenComputers Database Upgrade Tier 3

### GUI
![](https://i.imgur.com/sMcxEZK.png)

* middle slot => holds Items which can be scanned for their recipe with `getRecipeFromItem()` 
* bottom right slot => holds a database upgrade which stores the recipes _(note: the stackdata gets modified so you cant set an item in the database gui and just use the recipe, also it would probably make problems when used for other use cases, so clear the database with sneak + rightclick if you dont want use it for something else)_

## methods