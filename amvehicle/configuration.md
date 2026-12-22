# AmVehicle Configuration

All core settings live in `AmVehicle/shared/config.lua`, and per-class lockpick/hotwire difficulty tables live in `AmVehicle/shared/VehicleClassOptions.lua` (both kept open in `escrow_ignore`).

## Core & Persistence Settings

| Option | Default | Description |
| :--- | :--- | :--- |
| `Config.Debug` | `false` | Enables debug console prints. Keep `false` in production. |
| `Config.Inventory` | `'ox'` | Inventory adapter for physical item metadata: `'ox'` (`ox_inventory`) or `'qs'` (`qs-inventory`). |
| `Config.Persistent` | `true` | Keeps owned vehicles persistent in the world across disconnects & server restarts (includes `txAdmin` shutdown hooks). |
| `Config.VisualDamagePersistence` | `true` | Saves and restores broken doors, smashed windows, burst/punctured tyres, dirt level, and body/engine health. |
| `Config.EnableBikeHelmet` | `true` | Toggles automatic bike helmet equipping (`PedConfigFlag 380`). |
| `Config.SeatShuffle` | `true` | Allows front/back seat switching with `SHIFT + E`. |
| `Config.TargetTrailer` | `false` | Enables `ox_target` ramp/platform/attach controls for `tr2` car-carrier trailers. |
| `Config.PlateGenerate` | `".... ..."` | License plate generator mask (max 8 chars: `.` = letter/number, `1` = digit, `A` = letter, space counts as char). |

---

## Personal Menu (`F1`), Keys & Engine

```lua
Config.PersonalVehicleMenu = true
Config.OpenPersonalMenu    = { 'radialmenu' } -- 'radialmenu' | { 'radialmenu' } | { 'keybind', 'F1' }

Config.ItemKeys            = true     -- true = physical carkey item | false = DB keys only
Config.CarKeyItem          = 'carkey'
Config.DoorKeyBind         = false    -- Set 'U' to also allow keybind locking, or false for item-only
Config.KeyDelay            = 500
Config.KeyDistance         = 5

Config.VehicleEngine = {
    requireKeys = true,           -- Prevents driving/starting without keys or hotwire
    ToggleEngine = false,
    KeyBind = 'M',
    keepEngineOnWhenLeave = false,
}
```

---

## Vehicle Density

```lua
-- Disabled by default so your existing server population script is unaffected
Config.VehicleDensity = {
    CloseAllVehicles = true,
    density = false,
    VehicleDensity = 0.5,
    RandomVehicleDensity = 0.5,
    ParkedVehicleDensity = 0.5
}
```

---

## Locksmith (Key Copies & Lock Replacement)

{% hint style="info" %}
Automatically disabled when `Config.ItemKeys = false` — DB-only keys can already be shared or revoked directly inside the Personal Vehicles menu.
{% endhint %}

```lua
Config.Locksmith = {
    enabled = true,
    copyPrice = 150,           -- Price to duplicate a physical key
    changeLockPrice = 500,     -- Price to change locks (invalidates old/stolen keys & revokes shared DB keys)
    paymentAccount = 'money',  -- Primary account: 'money' (cash) or 'bank'
    fallbackToBank = true,     -- Fall back to bank if cash is insufficient
    useTarget = true,          -- Uses ox_target if started, otherwise TextUI [E]
    locations = {
        {
            label = 'Locksmith',
            coords = vec4(170.18, -1799.42, 29.32, 319.0),
            npc = 's_m_m_autoshop_02',
            blip = { enabled = true, sprite = 134, color = 46, scale = 0.7 }
        }
    }
}
```

---

## Car Alarm, Fuel, Radio & Engine Sound Permissions

```lua
Config.VehicleAlarm = {
    enabled = true,
    triggerOnFail = true,
    triggerOnSuccess = false,
    duration = 20000,
    flashLights = true,
    autoDispatch = true, -- Auto-detects ps-dispatch / cd_dispatch / rcore_dispatch / bub_mdt / qs-dispatch
}

Config.AutoFuel = true
Config.SetFuel  = nil -- Optional custom function(vehicleEntity, fuelLevel)

Config.Radio = {
    command = false, -- e.g. 'carradio' or false
    KeyBind = false, -- e.g. 'F7' or false
    radial = true,
    distance = 5,    -- 3D audio hearing radius
}

-- Jobs allowed to swap vehicle engine sounds (admins always allowed)
-- Example: Config.EngineSoundJobs = { mechanic = 0 }
Config.EngineSoundJobs = {}
```

---

## Notifications (`Config.Notify`)

All client-side notifications (locking/unlocking, keys, lockpicking, hotwiring, fake plates, transfers, etc.) are routed through `Config.Notify` inside `AmVehicle/shared/config.lua`. You can adjust position/duration or swap `lib.notify` for any notification script (`okokNotify`, `qb-core`, `esx`, etc.):

```lua
Config.Notify = function(data)
    lib.notify({
        title         = data.title,
        description   = data.description,
        position      = data.position or 'center-left',
        icon          = data.icon or 'ban',
        type          = data.type or 'warning',
        iconAnimation = data.iconAnimation or 'beat',
        iconColor     = data.iconColor or '#C53030',
        duration      = data.duration or 2000,
        showDuration  = true,
    })
end
```
