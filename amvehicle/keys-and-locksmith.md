# Keys, Locksmith & Personal Menu (`F1`)

## Key Modes

`AmVehicle` supports two key workflows controlled by `Config.ItemKeys` and `Config.DoorKeyBind`:

| Mode | Configuration | How It Works |
| :--- | :--- | :--- |
| **Physical Item Keys** *(Default)* | `Config.ItemKeys = true`, `Config.DoorKeyBind = false` | Retrieving a vehicle gives a `carkey` item linked to that vehicle's plate & `lockVersion`. Players use the `carkey` item in inventory to lock/unlock doors and must hold a valid key to start the engine (`Config.VehicleEngine.requireKeys = true`). Storing the vehicle removes the physical key automatically. |
| **Physical Keys + Keybind** | `Config.ItemKeys = true`, `Config.DoorKeyBind = 'U'` | Same physical item keys, plus pressing `U` near the vehicle locks/unlocks if you carry the key. |
| **Database Keys Only** | `Config.ItemKeys = false`, `Config.DoorKeyBind = 'U'` | No inventory item required. Owners, shared key holders, and authorized fleet members can lock/unlock with `U` and start the engine. |

{% hint style="info" %}
`AmVehicle` provides **both** `qbx_vehiclekeys` and `qb-vehiclekeys` natively and intercepts `vehiclekeys:client:SetOwner`, `qb-vehiclekeys:server:AcquireVehicleKeys`, and `GiveKeys`/`RemoveKeys`/`HasKeys` exports with server-side anti-exploit checks.

Dealerships such as **`jg-dealerships`**, **`qbx_vehicleshop`**, **`qb-vehicleshop`**, **`okokVehicleShop`**, **`vms_vehicleshop`**, and **`codem-vehicleshop`** grant physical keys automatically on purchase and test drives across **Qbox, QB-Core, and ESX Legacy** — simply choose `"qb-vehiclekeys"` or `"qbx_vehiclekeys"` (or `"auto"`) in your dealership config without installing any other key script.

For legacy free `esx_vehicleshop` (which has no key event), add 1 line on vehicle purchase — see `AmVehicle/INSTALL/dealership_keys_snippet.lua`.
{% endhint %}

---

## Locksmith NPC

Visit any Locksmith location configured in `Config.Locksmith.locations` (via `ox_target` or `[E]` TextUI) to open the custom **Graphite Locksmith NUI** — complete with live search, vehicle lock version & shared-key counts, one-click key duplication, and inline lock-change confirmation:

1. **Copy Key** (`copyPrice`, default `$150`): Prints a physical duplicate `carkey` item linked to the vehicle's current `lockVersion`.
2. **Change Locks** (`changeLockPrice`, default `$500`):
   - Increments the vehicle's `lockVersion` in the database and live statebag.
   - Immediately **invalidates every old or stolen physical key** (attempting to use an outdated key notifies the player that the locks were changed).
   - Revokes all shared DB key accesses and issues a fresh key matching the new lock version.

{% hint style="info" %}
The Locksmith NPC and blips are **automatically disabled** when `Config.ItemKeys = false`, since database-only keys are already managed directly through the Personal Vehicles menu.
{% endhint %}

---

## Personal Vehicles Menu (Radial Menu / `F1`) & Smart GPS

Open the **Personal Vehicles** panel from the `ox_lib` Radial Menu (`Config.OpenPersonalMenu = { 'radialmenu' }` or `'radialmenu'`, with automatic re-registration on login and `qbx_radialmenu` restarts) or via keybind (`{ 'keybind', 'F1' }`):
- **Search** owned vehicles by plate, model, custom name, or garage name.
- **Live Location & Status**: Every card displays whether the vehicle is **Stored** (`Garage: <name>`), **Outside** (`Outside • <last garage>`), or **Impounded** (`Impounded • <impound lot>`).
- **1-Click Smart GPS**: On vehicles currently outside, marks the live vehicle coordinates on the map, tracks moving vehicles while streamed in, and **automatically clears the GPS blip** as soon as you enter the vehicle or arrive within `15m`.
- **Automatic Rental Expiry Cleanup**: Expired rented and temporary vehicles are automatically purged from both the database and the world (across midnight and server restarts) so they never linger in the Personal Menu.
- **1-Click Manage Keys Modal**: Grant shared keys to another player by their Server ID or revoke shared keys anytime. (The exact same modal opens seamlessly from the Keys button inside `AmGarage`.)
