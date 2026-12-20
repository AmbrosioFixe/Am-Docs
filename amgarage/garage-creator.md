# In-Game Garage Creator (`/amgarage`)

Admins (`Config.CommandGroup`) can create, edit, teleport to, and delete garages live in-game without restarting the resource.

---

## Opening the Manager

Run `/amgarage` in chat. The panel has two tabs:
- **Create Garage**: Build and publish a new garage directly to the `amgarages` database table (synced immediately to all online players).
- **Garages List**: Search by name, ID, or job, filter by type (`Garage`, `Impound`, `Custom`), **Teleport (`TP`)**, **Edit** any setting or coordinate inline, or **Delete** (with 2-click confirmation).

---

## Garage Types

| Type | Behavior |
| :--- | :--- |
| **Garage** (`garage`) | Standard personal, public, or job/gang fleet garage. Supports storing & retrieving owned/fleet vehicles, favorites, custom names, and transfers. |
| **Impound** (`impound`) | Impound lot where players retrieve seized vehicles after paying the fee (and once any embargo date/time has expired). Authorized officers get a **Police** tab to release or pull Police-Only vehicles. |
| **Custom** (`custom`) | Predefined list of spawnable vehicles (validated live via `AmGarage:ValidModel`) with optional **Job/Gang**, **Min Grade (`0–50`)**, **Plate Prefix (up to 4 chars)**, and **Rent-a-Car** mode (hourly pricing & automatic expiration). |

---

## Interactive Coordinate & Zone Pickers

At the bottom of the Create form (and inside each Edit drawer), 3 interactive tools collapse the menu into a compact bottom keybind bar while you position points in the world:

1. **Coords**: Places the interaction point (NPC, parking pay prop, or center point) with `x, y, z, heading`.
2. **Set Zone**: Draw a polyzone around the garage area (`[MB1]` add point, `[MB2]` undo, `[SCROLL]` height, `[ENTER]` save — requires at least **3 points**).
3. **Spawn Coords**: Place one or more vehicle spawn slots (`[MB1]` place slot, `[G]` switch preview car model, `[SCROLL]` rotate heading, `[ENTER]` save). When retrieving a vehicle, `AmGarage` automatically picks the nearest clear slot.

---

## Garage Options Explained

| Toggle | Effect |
| :--- | :--- |
| **Blip** | Show/hide map blip (uses `Blip Sprite` & `Blip Color` when `stackBlips = false`). |
| **Inside the Vehicle** | Warps the player straight into the driver seat when spawning a vehicle. |
| **Mixed Garage** (`isShared`) | On public garages: shows all owned vehicles regardless of where they are parked. On job/gang garages: mixes personal + fleet vehicles (when **OFF**, job/gang garages show **only** that job/gang's non-rented fleet vehicles). |
| **Bosses add vehicles** (`bossAdd`) | Enables Boss Fleet Management (UI button + `ox_target` + `[G]` TextUI) for job/gang bosses. |
| **Show Pound** (`showPound`) | Also lists impounded vehicles inside this garage with a GPS button to the impound lot. |
| **Prop** | Spawns a parking meter prop (`prop_parkingpay`) instead of an NPC on `target` garages. |
| **Rent a Vehicle** (`rent`) | Turns a `Custom` garage into a timed Rent-a-Car station (`1h / 2h / 4h / 8h` options, Cash/Bank payment, countdown timer shown in Garage UI). |
| **Debug** | Draws the polyzone wireframe in-game for quick verification. |

---

## Automatic Vehicle Protection When Deleting Garages

Deleting a garage or impound lot in `/amgarage` will **never lose player vehicles**:

- **Other garages / impounds exist:** All stored or impounded vehicles inside the deleted garage are automatically moved to another compatible garage (matching vehicle type and job/gang fleet when applicable) or compatible impound lot.
- **All garages or all impounds are deleted:** Vehicles are flagged as safely safeguarded (`orphanedGarage = true`) in the database — keeping impounded vehicles' fines, officer records, and embargoes intact — and are **automatically adopted** into the next compatible garage/impound you create (or on startup if `Config.DefaultGarages = true`).
- **Safety fallback:** Even if garages are cleared directly in the database, any non-house vehicle pointing to a missing garage automatically appears in any compatible public garage or impound the player opens.

