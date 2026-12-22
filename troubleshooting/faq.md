# Troubleshooting & FAQ

### Players see "Searching for keys" or need to lockpick twice on Qbox / QB-Core
**Cause:** `qbx_vehiclekeys` or `qb-vehiclekeys` is still running alongside `AmVehicle`.

**Fix:** Remove/comment out `ensure qbx_vehiclekeys` (or `qb-vehiclekeys`) in your `server.cfg` and restart the server. `AmVehicle` already provides both `qbx_vehiclekeys` and `qb-vehiclekeys` compatibility natively.

---

### Impound fees are not arriving in the Police / Sheriff society account
**Fix:**
1. Verify your banking resource is started **before** `AmGarage` (`bablo-banking`, `Renewed-Banking`, `fd_banking`, `okokBanking`, `tgg-banking`, `qb-banking`, `qb-management`, `esx_addonaccount`, or `ox_core` are auto-detected).
2. Confirm the officer's job name (e.g. `police` or `sheriff`) matches a valid society account in your banking script — or set a fallback **Society** name on the Impound garage in `/amgarage`.
3. If you use a custom banking script, add a 3-line hook to `Config.AddSocietyMoney` in `AmGarage/Config.lua`.

---

### Players can't see any garages after installing
**Cause:** `Config.DefaultGarages` is `false` and no garages have been created in `/amgarage` yet.

**Fix:** Either set `Config.DefaultGarages = true` in `AmGarage/Config.lua` to load the built-in garages immediately, or run `/amgarage` in-game as an admin to create your own garages.

---

### Why are my personal or rented cars hidden inside a Police / Gang garage?
**Expected behavior:** When **Mixed Garage** (`isShared`) is **OFF** on a job/gang garage, the garage acts as a strict department/gang fleet garage and hides personal & rented vehicles (and blocks storing them there). Turn **Mixed Garage ON** in `/amgarage` if you want members to access both personal and fleet vehicles in the same garage.

---

### Car Radio item doesn't play music
**Fix:**
1. Confirm [xsound](https://github.com/Xogy/xsound) is installed and started **before** `AmVehicle`.
2. Ensure the player is sitting in the **driver seat** of an **owned/registered** vehicle when installing `carradio`.
3. Open the radio via the `ox_lib` radial menu (or configure `Config.Radio.command` / `Config.Radio.KeyBind` in `AmVehicle/shared/config.lua`).

---

### Custom addon cars show a generic silhouette instead of a photo
**Fix:** Drop `<spawnName>.webp` (or `.png` / `.jpg`, lowercase spawn name) into `AmGarage/web/images/` and restart `AmGarage`. See [Custom Vehicle Images](../customization/vehicle-images.md).

---

### Do players automatically receive keys when buying a vehicle at a dealership?
**Yes!** `AmVehicle` provides both `qbx_vehiclekeys` and `qb-vehiclekeys` natively (across Qbox, QB-Core, and ESX Legacy). In dealerships like `jg-dealerships`, `okokVehicleShop`, `vms_vehicleshop`, or `qb-vehicleshop`, simply set `VehicleKeys = "qb-vehiclekeys"` (or `"qbx_vehiclekeys"` / `"auto"`) — do **not** install `qbx_vehiclekeys` or `qb-vehiclekeys` separately.

If you use the free default `esx_vehicleshop` (which has no key trigger), add 1 line on vehicle purchase using the snippet in `AmVehicle/INSTALL/dealership_keys_snippet.lua`.

---

### What happens to player vehicles if I delete a garage or delete ALL garages/impounds?
No vehicles are ever lost:
- If another compatible garage or impound exists, all vehicles inside the deleted garage are relocated there immediately.
- If **all** garages or **all** impounds are deleted, affected vehicles are kept safely flagged (`orphanedGarage = true`) and automatically moved into the next compatible garage or impound you create in `/amgarage` (or load via `DefaultGarages`).

---

### Which files are editable in the Escrow version?
- **AmGarage**: `Config.lua`, `DefaultGarages.lua`, `framework.lua`, `INSTALL/*.lua`, `locales/*.json`, `web/images/*`, and `web/build/assets/*.css`.
- **AmVehicle**: `shared/config.lua`, `shared/VehicleClassOptions.lua`, `server/framework.lua`, `resources/scriptBridge/scriptBridge.lua`, `import.lua`, `INSTALL/*.lua`, `sql/*.sql`, `locales/*.json`, and `web/build/assets/*.css`.

---

### Where can I find official links & open-source repositories?
- **Documentation (GitBook):** https://am-scripts-1.gitbook.io/am-scripts-docs
- **GitHub:** https://github.com/AmbrosioFixe
