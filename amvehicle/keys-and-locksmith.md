# Keys, Locksmith & Personal Menu (`F1`)

## Key Modes

`AmVehicle` supports two key workflows controlled by `Config.ItemKeys` and `Config.DoorKeyBind`:

| Mode | Configuration | How It Works |
| :--- | :--- | :--- |
| **Physical Item Keys** *(Default)* | `Config.ItemKeys = true`, `Config.DoorKeyBind = false` | Retrieving a vehicle gives a `carkey` item linked to that vehicle's plate & `lockVersion`. Players use the `carkey` item in inventory to lock/unlock doors and must hold a valid key to start the engine (`Config.VehicleEngine.requireKeys = true`). Storing the vehicle removes the physical key automatically. |
| **Physical Keys + Keybind** | `Config.ItemKeys = true`, `Config.DoorKeyBind = 'U'` | Same physical item keys, plus pressing `U` near the vehicle locks/unlocks if you carry the key. |
| **Database Keys Only** | `Config.ItemKeys = false`, `Config.DoorKeyBind = 'U'` | No inventory item required. Owners, shared key holders, and authorized fleet members can lock/unlock with `U` and start the engine. |

{% hint style="info" %}
`AmVehicle` includes `provide 'qbx_vehiclekeys'`, so dealerships and third-party scripts calling `exports.qbx_vehiclekeys:GiveKeys(...)` or `HasKeys(...)` automatically integrate with `AmVehicle`.
{% endhint %}

---

## Locksmith NPC

Visit any Locksmith location configured in `Config.Locksmith.locations` (via `ox_target` or `[E]` TextUI) to manage keys for your owned vehicles:

1. **Copy Key** (`copyPrice`, default `$150`): Prints a physical duplicate `carkey` item linked to the vehicle's current `lockVersion`.
2. **Change Locks** (`changeLockPrice`, default `$500`):
   - Increments the vehicle's `lockVersion` in the database and live statebag.
   - Immediately **invalidates every old or stolen physical key** (attempting to use an outdated key notifies the player that the locks were changed).
   - Revokes all shared DB key accesses and issues a fresh key matching the new lock version.

---

## Personal Vehicles Menu (`F1`) & Smart GPS

Press **`F1`** (configurable via `Config.OpenPersonalMenu`) to open the **Personal Vehicles** panel:
- **Search** owned vehicles by plate, model, custom name, or garage name.
- **Status Indicator**: Shows stored (green) vs outside (red) with garage tooltip on hover.
- **1-Click Smart GPS**: On vehicles currently outside, marks the live vehicle coordinates on the map, tracks moving vehicles while streamed in, and **automatically clears the GPS blip** as soon as you enter the vehicle or arrive within `15m`.
- **1-Click Manage Keys Modal**: Grant shared keys to another player by their Server ID or revoke shared keys anytime. (The exact same modal opens seamlessly from the Keys button inside `AmGarage`.)
