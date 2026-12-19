# Job/Gang Fleets & Impound System

## Shared Job / Society & Gang Fleets

`AmGarage` supports both **jobs** (e.g. `police`, `ambulance`, `mechanic`) and **gangs** (e.g. `ballas`, `vagos`, `families`) seamlessly.

### How to Create a Job or Gang Fleet Garage
1. Open `/amgarage` and create a **Garage** (`garagetype = garage`).
2. Enter the job or gang name in **Job / Gang** (e.g. `police` or `ballas`).
3. Configure filtering behavior:
   - **Mixed Garage OFF** (`isShared = false`): Only vehicles assigned to that job/gang are listed and allowed to be stored here (personal and rented cars are hidden/blocked).
   - **Mixed Garage ON** (`isShared = true`): Displays **All**, **Personal**, and **Fleet** tabs so members can manage both personal and fleet vehicles in one place.
4. Enable **Bosses add vehicles** (`bossAdd = true`) so job/gang bosses can manage the fleet in-game.

### Boss Fleet Management
When `bossAdd = true`, authorized bosses can:
- Open the **Fleet** button inside the Garage UI to add any eligible personal vehicle to the company/gang fleet or remove fleet vehicles.
- Target any personal vehicle inside the garage zone (`ox_target`) to add it straight to the company fleet (already-fleet vehicles hide this option automatically).
- Use `[G]` in `TextUI` mode or the radial menu entry.
- When a boss **removes** a vehicle from the fleet, it automatically returns to personal ownership and restores its original personal garage (`metadata.prevParking`, or falls back to a valid public garage).

---

## Police Impound System

Authorized officers (configured in `Config.TargetImpound`) can target any vehicle via `ox_target` → **Send to Impound**.

### Impound Dialog Options
- **Reason**: Displayed to the vehicle owner and officers inside the Impound UI.
- **Price**: Fee charged to retrieve the vehicle.
- **Select Impound**: Chooses among impound lots compatible with the vehicle's type (car, air, boat).
- **Time Seizure (Embargo)**: Optional minimum release date & 24h time — enforced on **both** the client UI (shows locked countdown) and server (blocks early retrieval).
- **Police Release Only**: Locks the vehicle so civilians cannot pay/retrieve it on their own until an authorized officer releases or withdraws it.

### Officer Tracking & Automatic Multi-Department Payouts
- Every impound stores the arresting officer's **name** and **department** (`impoundedBy`, `impoundedByJob`, `impoundedByJobLabel`), displayed cleanly inside the Impound UI (**Impounded by**).
- When the owner pays the impound fee, the money automatically routes to the **arresting officer's department society account** (e.g., if a `sheriff` officer impounded the car, funds go to `sheriff`; if `police` impounded it, funds go to `police`), falling back to the impound garage's `Society` field if needed.
- Authorized officers opening any Impound lot see a dedicated **Police** tab where they can:
  - **Release**: Clears `policeOnly` (and embargo lock) so the owner can retrieve the vehicle normally.
  - **Retrieve**: Pulls the seized vehicle out directly (e.g. for evidence or towing) without charging the officer.
- Officers can also clear an embargo/lock anytime via `exports.AmGarage:UnpoundVehicle(plate)`.
