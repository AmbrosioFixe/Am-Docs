# UI Themes (`:root` CSS Variables)

Every single NUI in **AmGarage** and **AmVehicle** is styled through plain CSS custom properties (`:root` variables) — **no Node.js, React, or Vite build step is required** to rebrand your server's colors, typography, or corner radii.

## Themeable Stylesheets

| Interface | File Path | Variable Prefix |
| :--- | :--- | :--- |
| **Garage & Impound NUI** | `AmGarage/web/build/assets/garage.css` | `--amg-*` |
| **Admin Creator (`/amgarage`)** | `AmGarage/web/build/assets/admin.css` | `--ama-*` |
| **Personal Vehicles (`F1`) & Keys** | `AmVehicle/web/build/assets/personal.css` | `--amp-*` |
| **Locksmith NPC NUI** | `AmVehicle/web/build/assets/locksmith.css` | `--aml-*` |
| **Car Radio NUI** | `AmVehicle/web/build/assets/radio.css` | `--amr-*` |

{% hint style="info" %}
All CSS files remain completely open and unencrypted under CFX Asset Escrow. After editing any `:root` value, simply run `ensure AmGarage` or `ensure AmVehicle` to see your new theme live in-game.
{% endhint %}

---

## Example: Changing the Primary Accent Color

To change the default emerald green buttons to **clean server blue** in `AmGarage/web/build/assets/garage.css`, edit just these lines at the top of the file:

```css
:root {
  --amg-accent-top: #3b82f6;
  --amg-accent-bottom: #2563eb;
  --amg-accent-border: #60a5fa;
  --amg-accent-hover-top: #4b8ff7;
  --amg-accent-hover-bottom: #2f6fef;
  --amg-accent-hover-border: #7cb3fb;
}
```

## Example: Sharper or More Rounded Corners

Each stylesheet exposes 4 consistent radius variables (`7px / 6px / 5px / 4px` by default):

```css
:root {
  --amg-radius-panel: 7px; /* Outer panel frame */
  --amg-radius-card: 6px;  /* Vehicle cards & sections */
  --amg-radius-ctrl: 5px;  /* Inputs, tabs & main buttons */
  --amg-radius-sm: 4px;    /* Plates & compact icon buttons */
}
```
Set them to `4px / 4px / 3px / 3px` for an ultra-tactical flat look, or `12px / 10px / 8px / 6px` for softer rounded corners.
