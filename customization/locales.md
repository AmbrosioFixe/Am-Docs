# Languages & Locales

Both **AmGarage** and **AmVehicle** use `ox_lib`'s locale system and include **100% complete translations** (Lua notifications, menus, targets, AND all 4 NUI interfaces) for **6 languages**:

| Code | Language | Files |
| :--- | :--- | :--- |
| `en` | English | `AmGarage/locales/en.json` & `AmVehicle/locales/en.json` |
| `pt` | Português | `AmGarage/locales/pt.json` & `AmVehicle/locales/pt.json` |
| `es` | Español | `AmGarage/locales/es.json` & `AmVehicle/locales/es.json` |
| `fr` | Français | `AmGarage/locales/fr.json` & `AmVehicle/locales/fr.json` |
| `de` | Deutsch | `AmGarage/locales/de.json` & `AmVehicle/locales/de.json` |
| `it` | Italiano | `AmGarage/locales/it.json` & `AmVehicle/locales/it.json` |

---

## Changing Your Server Language

Add or update the `ox:locale` convar in your `server.cfg` (before `ensure ox_lib`):

```cfg
setr ox:locale en
```
Replace `en` with `pt`, `es`, `fr`, `de`, or `it`.

---

## Adding a Custom Language

1. Duplicate `en.json` inside `AmGarage/locales/` and `AmVehicle/locales/` (for example `pl.json` or `nl.json`).
2. Translate the values on the right side while keeping the keys and `%s` / `%d` placeholders intact.
3. Set `setr ox:locale pl` in your `server.cfg` and restart the server.

{% hint style="info" %}
All `locales/*.json` files remain open and editable even in Escrow builds.
{% endhint %}
