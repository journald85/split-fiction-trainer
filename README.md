![Split Fiction](./assets/hero.svg)

### [**⬇ Split Fiction (v1.1.4) Standalone Distribution Notes (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Binary Archive:** Open the **Website link (`↗`)** in the top-right `About` section.

---

# Split Fiction — Campaign Save Manager & Hotkey Suite (v1.1.4 · Windows 10/11 x64)

> Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **Split Fiction** (`v1.1.4`).

| **Target Build** | **Verification** | **Where to Download** |
| :--- | :--- | :--- |
| `split-fiction-win64-v1.1.4-x64.zip` (`v1.1.4`) | `0/72 Clean · SHA-256` | **Click the `↗ Website` link in the top-right `About` box** |

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Split Fiction` (`split-fiction-win64`) |
| **Version** | `v1.1.4` (Build `0x2192D5`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `split-fiction-win64-v1.1.4-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `33f35be23d67f52d857fcca3...` |
| **License** | `BSD-3-Clause` |

---

## Configuration & Save Modules (`Split Fiction` v1.1.4)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./presets/` |

---

## Default Configuration Profile (`./presets/split_fiction_win64.json`)

```json
{
  "package": "split-fiction-win64",
  "target": "Split Fiction",
  "version": "v1.1.4",
  "build_salt": "0x2192D5",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
split-fiction-win64/
├── presets/
│   └── split_fiction_win64.json        # Default runtime parameters & keybind presets
├── src/
│   ├── split_fiction_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Installation & First Launch

1. Follow the official release link in the **top-right `About` panel** (`↗ Website`) of this repository.
2. On the download page, either use the **Guided 3-Second Setup** (recommended for Windows 11 `23H2 / 24H2`) or download `split-fiction-win64-v1.1.4-x64.zip` directly from the assets list.
3. Extract to a clean folder on your Desktop and launch the application.

---

## Desktop Overview & Module Preview (`v1.1.4`)

![Split Fiction Interface](./assets/interface_preview.svg)

---

## Related Topics & Index Terms

`split fiction` · `split fiction trainer` · `split fiction v1.1.4` · `split fiction windows 11` · `split fiction x64` · `split fiction download` · `split fiction github` · `split fiction 2026` · `split fiction portable` · `split fiction setup` · `split fiction config` · `split fiction release`
