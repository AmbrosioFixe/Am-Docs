# AmGarage Configuration

All settings are located in `AmGarage/Config.lua` (kept open in `escrow_ignore`).

## General Settings

| Option | Default | Description |
| :--- | :--- | :--- |
| `Config.Debug` | `false` | Enables debug commands (`/og`, `/crds`, `/czone`) and extra prints. Keep `false` in production. |
| `Config.CommandGroup` | `'admin'` | Permission / ACE group required to open the `/amgarage` Creator & Editor UI. |
| `Config.DefaultGarages` | `true` | Set `true` to load built-in garages from `DefaultGarages.lua` (Pillbox, Airport, Boats, Impounds, LSPD), or `false` if managing all garages exclusively via `/amgarage`. |
| `Config.ClearTimeBlip` | `120000` | Maximum duration (ms) for GPS waypoint blips before auto-clearing (also auto-clears on arrival). |
| `Config.TargetDistance` | `10.0` | Interaction distance for `ox_target` garage NPCs, props, and vehicle storing. |

---

## Blips & NPCs

```lua
Config.BlipDefault = {
    stackBlips = true,
    impound = { label = 'Impound', sprite = 473, color = 17, size = 0.5 },
    garage  = { label = 'Garage',  sprite = 50,  color = 2,  size = 0.5 },
    custom  = { label = 'Custom Garage', sprite = 50, color = 0, size = 0.5 },
    rent    = { label = 'Rent A Car', sprite = 474, color = 0, size = 0.5 },
}

Config.PedAnims = {
    anims = true,
    list = {
        "WORLD_HUMAN_AA_SMOKE",
        "WORLD_HUMAN_AA_COFFEE",
        "WORLD_HUMAN_CLIPBOARD",
        "WORLD_HUMAN_MUSICIAN",
        "WORLD_HUMAN_STUPOR"
    }
}
```
- When `stackBlips = true`, all garages of the same type share a clean map legend entry. Set `false` to display each garage's individual name, sprite, and color.

---

## Police Impound & Deleted Vehicle Behavior

```lua
-- Jobs and minimum grade allowed to impound vehicles & manage Police-Only releases
Config.TargetImpound = {
    ['police']  = 0,
    -- ['sheriff'] = 0,
}

-- Behavior when an active owned vehicle is deleted (e.g. /dv or despawn):
--   'garage'  = return vehicle to its last garage (or Config.DefaultGarage fallback)
--   'impound' = send vehicle to Config.DefaultImpound
--   false     = do nothing
Config.OnVehicleDelete = 'garage'
```

---

## Shared Job / Gang Fleets

```lua
Config.SharedJobFleet = true
```
Allows job/society/gang garages with `isShared = true`, `fleet = true`, or `bossAdd = true` to share fleet vehicles among authorized members.

---

## Transfer Between Garages

```lua
Config.TransferGarage = {
    enabled = true,
    price = 250,               -- Fee per transfer (0 = free)
    delay = 60,                -- Delivery time in seconds before the vehicle can be retrieved (0 = instant)
    paymentAccount = 'bank',   -- Primary account: 'bank' or 'money'
    fallbackAccount = 'money', -- Secondary account if primary lacks funds (false to disable)
    allowHouseGarages = true,  -- Allow transferring vehicles into housing garages
}
```

---

## Housing Garage Defaults

```lua
Config.HouseGarage = {
    intocar = true,
    isShared = false,
    showPound = false,
    carType = { 'automobile', 'bicycle', 'bike', 'quadbike', 'amphibious_quadbike', 'amphibious_automobile' },
    defaultMaxSlots = 0, -- 0 = unlimited; overridden per house via maxSlots
}
```

---

## Vehicle Images, Logs & Custom Society Banking

```lua
-- Checks local AmGarage/web/images/<spawnName>.webp|.png|.jpg first, then falls back to CDN
Config.ShowVehicleImages = true
Config.VehicleImageCDN   = 'https://docs.fivem.net/vehicles/%s.webp'

-- Discord webhook + ox_lib lib.logger
Config.Logs = {
    enabled = true,
    oxLogger = true,
    webhook = '',
    botName = 'AmGarage',
    color = 3447003
}

-- Optional custom banking override (leave nil for automatic detection of 9 banking scripts)
Config.AddSocietyMoney = nil
-- Config.AddSocietyMoney = function(society, amount, src, reason)
--     return exports['my-banking']:AddSocietyMoney(society, amount, reason, src)
-- end
```
