# Item Bench

![](https://i.imgur.com/nhxupyB.png)
* 2x Piston
* 2x Iron Ingot
* 2x Microchip Tier3
* 1x Chest
* 1x PCB
* 1x Cable

This Feature is WIP and things may change in the future.

The item bench allows to infuse Nanomachines into Armor/Swords and Items that use Forge Energy Capability.

Once a infused item is equipped it will broadcast a wireless network message on Port 333

Supported commands are 
### `getDurability`
response: current durability + max durability

### `getAmmo`
response: ammo / clipSize for Techguns2 guns

### `getEnergy`
response: current energy / maxEnergy

### `ping` or `getName`
response: item name


example script for ping
```lua
component = require("component")
modem = component.modem
event = require("event")
port = 333

timeout = 20
replies = {}

function processPingReply(evt, dst, src, port, distance, cmd, name)
    print(src .. "\t" .. name)
    table.insert(replies, { src, name })
    timeout = 20
end

function pingAll()
    modem.open(port)
    event.listen("modem_message", processPingReply)

    modem.broadcast(port, "ping")

    while timeout > 0 do
        os.sleep(0.05)
        timeout = timeout - 1
    end

    event.ignore("modem_message", processPingReply)

    return replies
end

pingAll()
```