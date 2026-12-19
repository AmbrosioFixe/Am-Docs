# AmGarage & AmVehicle

Welcome to the official documentation for **AmGarage** and **AmVehicle** — an all-in-one, high-performance FiveM vehicle & garage ecosystem built to run at **0.00–0.01 ms idle** across **Qbox**, **ESX**, **QB-Core**, **ox_core**, and **Standalone**.

{% hint style="success" %}
**Replaces 6+ standalone scripts** in one unified graphite UI: Garages, Impounds, Vehicle Keys, Locksmith, Car Radio, Lockpick / Hotwire, Fake Plates, and World Persistence.
{% endhint %}

## What's Included

| Resource | Responsibility |
| :--- | :--- |
| **AmGarage** | Modern themeable Garage & Impound NUI, in-game `/amgarage` Creator & Editor, Job/Gang Shared Fleets, Boss Fleet Management, Timed Embargo & Police-Only Impounds, Rent-a-Car, Transfer Between Garages, and Housing Exports. |
| **AmVehicle** | Server-side vehicle persistence, visual damage persistence, physical item keys & DB keys, Locksmith NPC (copy keys & rekey locks), Personal Vehicles (`F1`) menu, Car Radio (`xsound`), Lockpick & Hotwire with per-class difficulty, Car Alarm & Auto-Dispatch, Fake Plates, Vehicle Transfers (`/transfercar`), and Auto-Fuel integration. |

## Key Highlights

- **Ultra-Low Performance Footprint**: `0.00–0.01 ms` idle on client (`resmon` verified) with zero bloated background loops.
- **Unified Themeable NUI**: All 4 interfaces (**Garage/Impound**, **Admin Creator**, **Personal Menu F1 & Keys**, **Car Radio**) expose `:root` CSS variables so you can rebrand colors, fonts, and corner radii in seconds without rebuilding anything.
- **Multi-Framework & Multi-Banking Out of the Box**: Auto-detects Qbox, ESX, QB-Core, `ox_core`, or Standalone — plus 9 popular banking/society scripts, 7 fuel systems, and 5 police dispatch resources.
- **Multi-Language Ready**: Ships with complete Lua + NUI translations for **English (`en`)**, **Portuguese (`pt`)**, **Spanish (`es`)**, **French (`fr`)**, **German (`de`)**, and **Italian (`it`)**.

## Quick Links

- [Requirements & Compatibility](getting-started/requirements.md)
- [3-Minute Installation Guide](getting-started/installation.md)
- [Inventory Items & Included PNG Icons](getting-started/inventory-items.md)
- [Housing Integration Exports](amgarage/transfer-and-housing.md)
- [UI Theme Customization (`:root` CSS)](customization/ui-themes.md)
