# Custom Vehicle Images

The **AmGarage** UI automatically displays crisp vehicle preview thumbnails inside garage cards, boss fleet lists, and garage transfer lists.

## Resolution Priority

For each vehicle, `AmGarage` resolves the image in this order:

1. **Local Override**: Checks `AmGarage/web/images/<spawnName>.webp`, `.png`, or `.jpg` first.
2. **CDN Fallback**: Loads from `Config.VehicleImageCDN` (defaults to `https://docs.fivem.net/vehicles/%s.webp` — covers all vanilla & DLC GTA V models automatically).
3. **Category SVG Fallback**: If an addon model has no local image and is not on the CDN, displays a clean vector silhouette matching the vehicle category (car, bike, truck, boat, or aircraft).

---

## Adding Images for Custom Addon Vehicles

1. Find the vehicle's spawn name in lowercase (for example, `gtr` or `rs6`).
2. Save a transparent `.webp` or `.png` image (recommended: `320×180` or `400×225`, `< 80 KB` for fast loading) into:
   ```text
   AmGarage/web/images/<spawnName>.webp
   ```
   *(e.g. `AmGarage/web/images/gtr.webp` or `AmGarage/web/images/rs6.png`)*
3. Restart `AmGarage` (`ensure AmGarage`) — `fxmanifest.lua` already includes `web/images/*`, so no manifest edits are needed!

---

## Disabling Vehicle Images or Using Your Own CDN

In `AmGarage/Config.lua`:

```lua
-- Disable thumbnails (uses clean minimal category icons only)
Config.ShowVehicleImages = false

-- Or point to your own hosted image CDN
Config.ShowVehicleImages = true
Config.VehicleImageCDN   = 'https://cdn.myserver.com/vehicles/%s.webp'
```
