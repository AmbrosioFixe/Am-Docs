# AmGarage Exports & Commands

## Commands

| Command | Permission | Description |
| :--- | :--- | :--- |
| `/amgarage` | `Config.CommandGroup` (`admin`) | Opens the in-game Garage Creator & Editor NUI. |
| `/og` | Debug only (`Config.Debug = true`) | Opens any loaded garage for testing at your current location. |
| `/crds` | Debug only (`Config.Debug = true`) | Launches the interactive coordinate picker. |
| `/czone` | Debug only (`Config.Debug = true`) | Launches the interactive polyzone creator. |

---

## Client Exports

```lua
-- Open any garage NUI with custom garage config table
exports.AmGarage:OpenGarage(garageData)

-- Store a vehicle into a garage
exports.AmGarage:SaveCar(saveData)

-- Housing garage helpers (string ID or config table)
exports.AmGarage:OpenHouseGarage(houseData)
exports.AmGarage:SaveHouseVehicle(houseData, entity)
exports.AmGarage:ToggleHouseGarage(houseData)

-- Boss Fleet management
exports.AmGarage:OpenBossFleetMenu(garageData)
exports.AmGarage:AddCarToCompany(garageData, entity)

-- Police Impound & Embargo removal
exports.AmGarage:ImpoundVehicle(vehicleEntity)
exports.AmGarage:UnpoundVehicle(plate) -- Pass nil to open plate input dialog

-- Retrieve all loaded garages (pass true to return total count only)
local garages = exports.AmGarage:GetGaragesData(count)

-- Interactive zone & coordinate picker tools
exports.AmGarage:CreateZone(name, textui, callback)
exports.AmGarage:CopyCoords(action, entityType, callback, options)
```
