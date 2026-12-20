# Garage Transfers & Housing Exports

## Vehicle Transfer Between Garages

When `Config.TransferGarage.enabled = true`, players opening any non-shared public garage (or housing garage when `allowHouseGarages = true`) see a **Transfer** button in the header — and a quick **"Transfer from another garage"** button whenever the garage is empty.

### How It Works
- Lists all **stored, non-impounded, non-fleet** personal vehicles currently parked in **other** garages whose vehicle type matches the current garage (e.g. boats cannot be transferred into a car garage).
- Shows each vehicle's thumbnail, plate, current garage name, the configured transfer fee (`Config.TransferGarage.price`, or **Free** when set to `0`), and delivery time (`Config.TransferGarage.delay` in seconds, `0` = instant).
- When `delay > 0`, the vehicle enters an **In transit** state with a **live 1-second countdown** in the Garage UI, persists across server restarts/logouts (`metadata.transferUntil`), and unlocks the **Retrieve** button automatically once delivered (enforced server-side).
- Server-side validated: verifies ownership, stored status, distance to garage, slot capacity (for house garages), and deducts the fee from `paymentAccount` (with optional `fallbackAccount`).

---

## Housing Integration Exports

`AmGarage` ships with 3 plug-and-play client exports designed for **ps-housing**, **qbx_properties**, **nolag_properties**, **qb-houses**, **qs-housing**, or any custom housing script (copy-paste templates are also included in `AmGarage/INSTALL/housing_examples.lua`).

### Export Signatures

```lua
-- Open the house garage UI (on foot)
exports.AmGarage:OpenHouseGarage(houseData)

-- Store current (or specified) vehicle into the house garage
exports.AmGarage:SaveHouseVehicle(houseData, entity)

-- Single-trigger helper: stores if sitting in driver seat, otherwise opens the house garage
exports.AmGarage:ToggleHouseGarage(houseData)
```

`houseData` accepts either a **simple string** (`'house_101'`) or a **table**:

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `id` | `string` | `'house_garage'` | Unique database parking ID for this property. |
| `label` | `string` | `id` | Display title shown in the Garage NUI header. |
| `coords` | `vector4 \| vector3` | Player position | Single spawn point for vehicles retrieved from this house. |
| `spawnpos` | `vector4[]` | `{ coords }` | Array of multiple spawn points (auto-picks clearest slot). |
| `maxSlots` | `number` | `Config.HouseGarage.defaultMaxSlots` | Max vehicles stored in this house (`0` = unlimited). Enforced on both store and transfer. |
| `intocar` | `boolean` | `Config.HouseGarage.intocar` | Warp player into driver seat on spawn. |
| `isShared` | `boolean` | `Config.HouseGarage.isShared` | Show all owned vehicles in this house garage. |
| `carType` | `string[]` | `Config.HouseGarage.carType` | Allowed vehicle categories. |

---

### Ready-to-Paste Housing Examples

{% tabs %}
{% tab title="ps-housing" %}
```lua
exports.AmGarage:ToggleHouseGarage({
    id = 'house_' .. tostring(property.property_id),
    label = property.street or ('House #' .. tostring(property.property_id)),
    coords = property.garage_data and vec4(
        property.garage_data.x,
        property.garage_data.y,
        property.garage_data.z,
        property.garage_data.h or 0.0
    ) or nil,
    maxSlots = 6,
})
```
{% endtab %}

{% tab title="qbx_properties / qb-houses" %}
```lua
-- Open house garage (on foot):
exports.AmGarage:OpenHouseGarage({
    id = 'property_' .. tostring(propertyId),
    label = propertyName or ('Property #' .. tostring(propertyId)),
    spawnpos = { vec4(garageCoords.x, garageCoords.y, garageCoords.z, garageCoords.w) },
    maxSlots = 4,
})

-- Store vehicle (in driver seat):
exports.AmGarage:SaveHouseVehicle({
    id = 'property_' .. tostring(propertyId),
    label = propertyName or ('Property #' .. tostring(propertyId)),
    maxSlots = 4,
})
```
{% endtab %}

{% tab title="nolag_properties / qs-housing" %}
```lua
exports.AmGarage:ToggleHouseGarage({
    id = 'house_' .. tostring(houseId),
    label = houseLabel,
    coords = garageVector4,
    maxSlots = 4,
})
```
{% endtab %}

{% tab title="1-Line Minimal" %}
```lua
exports.AmGarage:ToggleHouseGarage('house_101')
```
{% endtab %}
{% endtabs %}
