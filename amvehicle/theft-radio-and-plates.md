# Lockpick, Hotwire, Radio & Fake Plates

## Lockpicking & Hotwiring (`lockpick` / `wirecutt`)

### Lockpick (`lockpick`)
- Stand next to any **locked** vehicle and use the `lockpick` item (already unlocked vehicles notify the player immediately without wasting the item).
- Plays a smooth standing repair animation (`mini@repair` / `fixing_a_ped`) and runs an `ox_lib` skill check scaled by **vehicle class**.
- On **success**: unlocks the vehicle doors immediately on the first attempt (requests network control reliably even on synced NPC/player vehicles).
- On **failure**: triggers the synced car alarm, flashes headlights, and alerts police via auto-detected dispatch (`Config.VehicleAlarm`).

### Hotwire (`wirecutt`)
- Sit in the **driver seat** of a vehicle you don't have keys for and use the `wirecutt` item.
- Runs a harder class-scaled skill check with hotwire animation (`veh@std@ds@base` / `hotwire`).
- On **success**: stops any active alarm, starts the engine, sets the `hotwired` statebag, and grants vehicle keys (`carkey` item if `ItemKeys = true` or temporal key access).

### Per-Class Difficulty (`shared/VehicleClassOptions.lua`)
Edit `AmVehicle/shared/VehicleClassOptions.lua` to tune skill-check difficulty per GTA V vehicle class (`0–22`):
- **Compacts / Sedans / SUVs / Vans / Utility**: `easy` / `medium`
- **Coupes / Muscle / Sports Classics / Off-Road**: `medium` / `hard`
- **Sports / Super / Military / Emergency / Helicopters / Planes**: `hard` / `very_hard`

---

## Fake License Plates (`fakeplate`)

- Each `fakeplate` item carries its own **unique randomized license plate** stored inside item metadata (`ox_inventory`).
- Stand near the rear bumper of a vehicle **you own** (outside the vehicle) and use `fakeplate`:
  - Installs the fake plate with a smooth bumper animation and updates live plate + database metadata.
  - Using the item again restores the original plate cleanly.
  - While a fake plate is active, garages and keys continue working seamlessly while showing the fake plate on the vehicle and marking the original plate in the Garage UI.

---

## In-Vehicle Car Radio (`carradio` + `xsound`)

- Requires [xsound](https://github.com/Xogy/xsound).
- Sit in the **driver seat** of an owned vehicle and use the `carradio` item to permanently install a stereo in that vehicle.
- Open the Radio NUI via `ox_lib` Radial Menu (`Config.Radio.radial = true`), optional command, or optional keybind:
  - Paste any YouTube / direct audio URL, adjust volume, seek timeline, pause/stop, and save favorite tracks to a searchable slide-out playlist drawer.
  - 3D audio stays synced to the moving vehicle for nearby players within `Config.Radio.distance` (even if a fake plate is installed or removed mid-song).
  - **Automatic GTA Radio Mute**: While custom Car Radio music is playing, the native GTA V vehicle radio is automatically muted for the driver and all passengers (and re-enabled when paused or stopped).

---

## Visual Damage Persistence & Vehicle Transfers

- **Visual Damage Persistence** (`Config.VisualDamagePersistence = true`): Missing doors, broken windows, burst tyres, dirt level, and engine/body health are saved when exiting, storing, or restarting the server and reapplied on spawn.
- **Vehicle Transfers (`/transfercar <targetId> [plate]`)**: Lets owners securely transfer vehicle ownership to a nearby player with a confirmation dialog, live statebag & key transfer, fleet protection (blocks transferring company fleet cars until removed), and Discord/logger audit trail.
