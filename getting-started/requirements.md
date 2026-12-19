# Requirements & Compatibility

## Mandatory Dependencies

| Resource | Purpose | Link |
| :--- | :--- | :--- |
| **ox_lib** | Callbacks, polyzones, menus, skill checks, locales, notifications | [overextended/ox_lib](https://github.com/overextended/ox_lib) |
| **oxmysql** | Async MySQL / MariaDB database queries | [overextended/oxmysql](https://github.com/overextended/oxmysql) |
| **OneSync** | Required for server-side vehicle state & persistence | Built into FXServer |

## Optional Dependencies

| Resource | Required For |
| :--- | :--- |
| **ox_inventory** or **qs-inventory** | Physical key items (`carkey`), `lockpick`, `wirecutt`, `fakeplate`, and `carradio` items |
| **ox_target** | Target-based garages, NPC/Prop interaction, Police Impound target, Locksmith target, and `tr2` trailer controls |
| **xsound** | In-vehicle Car Radio (`carradio`) synced 3D audio playback |

---

## Auto-Detected Integrations

Both `AmVehicle` and `AmGarage` automatically detect your server's stack on startup — no manual framework switches required:

### Frameworks
- **Qbox** (`qbx_core`)
- **ESX Legacy** (`es_extended`)
- **QB-Core** (`qb-core`)
- **ox_core** (`ox_core`)
- **Standalone**

### Banking / Society Payouts (Impounds)
- `bablo-banking`
- `Renewed-Banking`
- `fd_banking`
- `okokBanking`
- `tgg-banking`
- `qb-banking`
- `qb-management`
- `esx_addonaccount`
- `ox_core` group accounts
- Plus an optional custom `Config.AddSocietyMoney` callback in `AmGarage/Config.lua`

### Fuel Systems
- `ox_fuel`
- `LegacyFuel`
- `cdn-fuel`
- `lc_fuel`
- `ps-fuel`
- `Renewed-Fuel`
- `ti_fuel`
- GTA native fuel fallback + optional `Config.SetFuel` override in `AmVehicle/shared/config.lua`

### Police Dispatch (Theft Alarms)
- `ps-dispatch`
- `cd_dispatch`
- `rcore_dispatch`
- `bub_mdt`
- `qs-dispatch`
- Plus optional custom `dispatch` hooks on `Config.LockPickItem` and `Config.HotWireItem`
