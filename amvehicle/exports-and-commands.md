# AmVehicle Exports & Commands

## Commands

Command names are configurable in `AmVehicle/shared/config.lua` under `Config.Commands`:

| Command | Permission | Arguments | Description |
| :--- | :--- | :--- | :--- |
| `/transfercar` | Everyone (owner / admin) | `<targetId> [plate]` | Transfers ownership of your vehicle to a nearby player with confirmation dialog. |
| `/givecar` | `group.admin` | `<targetId>` | Opens dialog to grant a permanent, temporary, or job/gang vehicle. |
| `/setcarowner` | `group.admin` | `<targetId>` | Assigns the vehicle the target player is currently sitting in to them. |
| `/saveAllcars` | `group.admin` | `[true]` | Saves all active persistent vehicles (pass `true` to also delete them). |
| `/spawnAllcars` | `group.admin` | — | Force-spawns all persistent world vehicles from the database. |

---

## Server Exports

```lua
-- Access full Vehicles API (or use '@AmVehicle/import.lua' in fxmanifest.lua)
local Vehicles = exports.AmVehicle:vehicle()

exports.AmVehicle:CreateVehicle(data, callback)
exports.AmVehicle:TransferVehicle(source, vehicleIdOrPlate, targetSource)
exports.AmVehicle:GetVehiclesByJob(jobOrGangName)
exports.AmVehicle:SetVehicleJob(plate, jobName) -- Pass nil to return to personal ownership
exports.AmVehicle:PlateExist(plate)
exports.AmVehicle:GeneratePlate()
exports.AmVehicle:ItemCarKeys(source, action, plate) -- action: 'add' | 'delete'
exports.AmVehicle:GetClientProps(source, netId)
exports.AmVehicle:AddTemporalVehicle(source, entity, data)
exports.AmVehicle:HasKey(source, entity)
exports.AmVehicle:SetEngineSound(entityOrNetId, soundName)
exports.AmVehicle:FadeAndDeleteEntity(entity, timeoutMs)
exports.AmVehicle:RefreshAwait()
```

### `qbx_vehiclekeys` & `qb-vehiclekeys` Compatibility Bridge (Server & Client)
Because `AmVehicle` declares both `provide 'qbx_vehiclekeys'` and `provide 'qb-vehiclekeys'`, third-party resources (such as `jg-dealerships`, `qbx_vehicleshop`, `qb-vehicleshop`, `okokVehicleShop`, `vms_vehicleshop`, or job spawners — across **Qbox, QB-Core, and ESX Legacy**) work out of the box via:

```lua
-- Server exports
exports.qbx_vehiclekeys:GiveKeys(source, vehicleEntity)
exports.qbx_vehiclekeys:RemoveKeys(source, vehicleEntity)
exports.qbx_vehiclekeys:HasKeys(source, vehicleEntity)

exports['qb-vehiclekeys']:GiveKeys(source, plate)
exports['qb-vehiclekeys']:RemoveKeys(source, plate)
exports['qb-vehiclekeys']:HasKeys(source, plate)

-- Client exports & events (validated server-side against exploits)
exports.qbx_vehiclekeys:HasKeys(vehicleEntity)
exports['qb-vehiclekeys']:HasKeys(plateOrEntity)
TriggerEvent('vehiclekeys:client:SetOwner', plate)
TriggerServerEvent('qb-vehiclekeys:server:AcquireVehicleKeys', plate)
```

---

## Client Exports

```lua
local Vehicles = exports.AmVehicle:vehicle()

exports.AmVehicle:SetFuel(vehicleEntity, fuelLevel)
exports.AmVehicle:GetFuel(vehicleEntity)
exports.AmVehicle:GetVisualDamage(vehicleEntity)
exports.AmVehicle:ApplyVisualDamage(vehicleEntity, damageTable)
exports.AmVehicle:HasKeyClient(entity)
exports.AmVehicle:ItemCarKeysClient(action, plate)
exports.AmVehicle:useCarKey(data, slot)
exports.AmVehicle:AddTemporalVehicleClient(entity)
exports.AmVehicle:VehicleKeysMenu(plate, callback)
exports.AmVehicle:OpenLocksmith()
exports.AmVehicle:SetEngineSound(entity, soundName)
```
