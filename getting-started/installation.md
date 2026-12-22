# Installation

Follow these 4 steps to install **AmVehicle** and **AmGarage** cleanly on your server.

---

## Step 1 — Import Database SQL

Open the `AmVehicle/sql/` folder and import **only the single `.sql` file** matching your framework (compatible with both MariaDB and MySQL 8.0+):

{% tabs %}
{% tab title="Qbox / QB-Core" %}
Import `AmVehicle/sql/qbox_qbcore.sql` into your database.

Adds/ensures `mileage`, `metadata`, `pound`, `stored`, `type`, and `job` columns on `player_vehicles` and automatically migrates existing Qbox/QB-Core `state` values (`1` = stored, `2` = impounded) without losing any player vehicles.
{% endtab %}

{% tab title="ESX / Standalone" %}
Import `AmVehicle/sql/esx_standalone.sql` into your database.

Creates `owned_vehicles` if missing and adds all required columns (`id`, `mileage`, `parking`, `stored`, `pound`, `job`, `type`, `coords`, `metadata`).
{% endtab %}

{% tab title="ox_core" %}
Import `AmVehicle/sql/ox_core.sql` into your database.

Adds required persistence & garage columns (`mileage`, `parking`, `stored`, `pound`, `coords`, `metadata`) to the `vehicles` table.
{% endtab %}
{% endtabs %}

{% hint style="info" %}
The `amgarages` table used by **AmGarage** is created automatically on first server start — no separate SQL import is needed for `AmGarage`.
{% endhint %}

### Migrating from Another Garage Script (`qbx_garages`, `qb-garages`, `jg-advancedgarages`, `cd_garage`, `esx_garage`)
- **Old garage names are migrated automatically:** On first startup, **AmGarage** automatically detects vehicles parked in old garage names from previous scripts (e.g. `pillboxgarage`, `motelgarage`, `Legion Square`) and moves them into a compatible garage (`Pillbox Hill`, `Los Santos Airport Garage`, `La Puerta Boat Garage`, or `Impound Car`).
- **From `jg-advancedgarages` or `cd_garage`:** Uncomment and run the 2 optional migration lines at the bottom of your `.sql` file (`in_garage = 1` → `stored = 1`, `impound = 1` → `pound = '1'`) once before starting the server so stored/impounded states transfer cleanly.

---

## Step 2 — Disable Conflicting Key Scripts

{% hint style="warning" %}
**Important for Qbox & QB-Core servers:** Disable or remove `qbx_vehiclekeys` / `qb-vehiclekeys` from your `server.cfg`!

`AmVehicle` already includes `provide 'qbx_vehiclekeys'` and `provide 'qb-vehiclekeys'` and implements its own locks, lockpicking, hotwiring, and key-gated engine ignition. Running both resources simultaneously will cause double key checks and lockpick conflicts.
{% endhint %}

---

## Step 3 — Add Resources to `server.cfg`

Place both `AmVehicle` and `AmGarage` inside your `resources/` directory and ensure them in this exact order:

```cfg
ensure ox_lib
ensure oxmysql
# ensure ox_inventory   # optional
# ensure ox_target      # optional
# ensure xsound         # optional (for Car Radio)

ensure AmVehicle
ensure AmGarage
```

---

## Step 4 — Install Inventory Items & Icons (Optional)

If you use physical keys (`Config.ItemKeys = true`), lockpicks, wire cutters, fake plates, or car radios, follow the [Inventory Items & Icons](inventory-items.md) page using the ready-to-paste snippets and transparent PNG icons in `AmVehicle/INSTALL/`.

---

## Step 5 — Set Up Your Garages

You have two options:

1. **Instant Built-In Garages**: Open `AmGarage/Config.lua` and set `Config.DefaultGarages = true` to immediately spawn the built-in garages defined in `DefaultGarages.lua` (Pillbox Hill, Airport, Boats, Impounds, LSPD).
2. **In-Game Creator (`/amgarage`)**: Join the server with admin permissions (`Config.CommandGroup`) and run `/amgarage` to create, position, and edit all your garages live.
