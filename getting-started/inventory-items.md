# Inventory Items & Icons

Ready-to-paste item definitions and **5 transparent 256×256 PNG icons** are included inside `AmVehicle/INSTALL/`.

## Included Icons (`AmVehicle/INSTALL/images/`)

| Preview | Item Name | Filename | Function |
| :---: | :--- | :--- | :--- |
| ![Car Key](../assets/carkey.png) | `carkey` | `carkey.png` | Physical vehicle key fob (locks/unlocks doors & starts engine) |
| ![Lockpick](../assets/lockpick.png) | `lockpick` | `lockpick.png` | Picks locked vehicle doors via class-scaled skill check |
| ![Wire Cutter](../assets/wirecutt.png) | `wirecutt` | `wirecutt.png` | Hotwires vehicle from driver seat and grants keys |
| ![Fake Plate](../assets/fakeplate.png) | `fakeplate` | `fakeplate.png` | Swaps real plate with a unique per-item fake plate |
| ![Car Radio](../assets/carradio.png) | `carradio` | `carradio.png` | Installs permanent 3D stereo radio in an owned vehicle |

Copy all 5 PNG files from `AmVehicle/INSTALL/images/` into your inventory's images directory:
- **ox_inventory**: `ox_inventory/web/images/`
- **qs-inventory**: `qs-inventory/html/images/`
- **qb-inventory**: `qb-inventory/html/images/`

---

## Item Definitions

{% tabs %}
{% tab title="ox_inventory (data/items.lua)" %}
Copy from `AmVehicle/INSTALL/ox_inventory_items.lua` into `ox_inventory/data/items.lua`:

```lua
['carkey'] = {
    label = 'Car Key',
    weight = 10,
    stack = false,
    close = true,
    consume = 0,
    client = {
        export = 'AmVehicle.useCarKey'
    }
},

['lockpick'] = {
    label = 'Lockpick',
    weight = 150,
    stack = true,
    close = true,
    server = {
        export = 'AmVehicle.lockpick'
    }
},

['wirecutt'] = {
    label = 'Wire Cutter',
    weight = 200,
    stack = true,
    close = true,
    server = {
        export = 'AmVehicle.hotwire'
    }
},

['fakeplate'] = {
    label = 'Fake Plate',
    weight = 350,
    stack = false,
    close = true,
    consume = 0,
    server = {
        export = 'AmVehicle.fakeplate'
    }
},

['carradio'] = {
    label = 'Car Radio',
    weight = 500,
    stack = false,
    close = true,
    consume = 0,
    server = {
        export = 'AmVehicle.amradio'
    }
},
```
{% endtab %}

{% tab title="QB-Core / qs-inventory (shared/items.lua)" %}
Copy from `AmVehicle/INSTALL/qb_qs_items.lua` into `qb-core/shared/items.lua` and set `Config.Inventory = 'qs'` in `AmVehicle/shared/config.lua` if using `qs-inventory`:

```lua
['carkey'] = {
    name = 'carkey',
    label = 'Car Key',
    weight = 10,
    type = 'item',
    image = 'carkey.png',
    unique = true,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = 'Vehicle key fob'
},

['lockpick'] = {
    name = 'lockpick',
    label = 'Lockpick',
    weight = 150,
    type = 'item',
    image = 'lockpick.png',
    unique = false,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = 'Tool used to pick locked vehicle doors'
},

['wirecutt'] = {
    name = 'wirecutt',
    label = 'Wire Cutter',
    weight = 200,
    type = 'item',
    image = 'wirecutt.png',
    unique = false,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = 'Heavy-duty pliers used to hotwire vehicles'
},

['fakeplate'] = {
    name = 'fakeplate',
    label = 'Fake Plate',
    weight = 350,
    type = 'item',
    image = 'fakeplate.png',
    unique = true,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = 'Replaceable license plate'
},

['carradio'] = {
    name = 'carradio',
    label = 'Car Radio',
    weight = 500,
    type = 'item',
    image = 'carradio.png',
    unique = true,
    useable = true,
    shouldClose = true,
    combinable = nil,
    description = 'Installable in-vehicle stereo radio'
},
```
{% endtab %}
{% endtabs %}

{% hint style="warning" %}
Keep `consume = 0` on `carkey`, `fakeplate`, and `carradio` in `ox_inventory`. The server handles item metadata updates and consumption safely so items are never lost if a player cancels or fails a check.
{% endhint %}
