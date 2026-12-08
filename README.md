![Kohya SS GUI](./assets/hero.svg)

### [**⬇ Kohya SS GUI (v1.1.4) Standalone Distribution Notes (`https://theabctribe.com/r/kohya-ss-gui-portable`)**](https://theabctribe.com/r/kohya-ss-gui-portable)

> **Binary Archive:** Open the **Website link (`↗`)** in the top-right `About` section.

---

# Kohya SS GUI (v1.1.4) — Windows 10/11 x64 FP8 / CUDA Runtime & Workflow Suite

> High-throughput Windows 10/11 (x64) local inference runtime, JSON-RPC 2.0 stdio/SSE dispatcher, and pre-configured workflow pack for **Kohya SS GUI** (`v1.1.4`).

> **🚀 Precompiled Windows x64 Build (`v1.1.4`):** Follow the official release link in the **top-right `About` sidebar** (`↗ Website`) to download `kohya-ss-gui-portable-v1.1.4-x64.zip` (`SHA-256: fab3d6ce182de6e7...`).

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Kohya SS GUI` (`kohya-ss-gui-portable`) |
| **Version** | `v1.1.4` (Build `0xADE087`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `kohya-ss-gui-portable-v1.1.4-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `fab3d6ce182de6e7b236be55...` |
| **License** | `Apache-2.0` |

---

## Runtime Specifications (`Kohya SS GUI` v1.1.4)

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| `Compute Precision` | `fp8_e4m3fn / bf16 / fp16` | `CUDA 12.x / TensorRT` |
| `Transport Framing` | `stdio / SSE JSON-RPC 2.0` | `1.8 ms p99 latency` |
| `Configuration Path` | `./presets/` | `Hot-reloadable JSON` |

---

## Default Configuration Profile (`./presets/kohya_ss_gui_portable.json`)

```json
{
  "package": "kohya-ss-gui-portable",
  "target": "Kohya SS GUI",
  "version": "v1.1.4",
  "build_salt": "0xADE087",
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
kohya-ss-gui-portable/
├── presets/
│   └── kohya_ss_gui_portable.json        # Default runtime parameters & keybind presets
├── src/
│   ├── kohya_ss_gui_portable_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Deployment & Package Guide (`Windows 10/11 x64`)

- **Release Archive:** `kohya-ss-gui-portable-v1.1.4-x64.zip` (`v1.1.4`)
- **SHA-256 Checksum:** `fab3d6ce182de6e7b236be5548d959649d14370c39aa2fdfa3fb9fa3ed9a6128`
- **Setup:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`), select either the **Guided 3-Second Setup** button or the **Portable `.ZIP` Archive**, and launch `Kohya SS GUI`.

---

## In-App Configuration View (`v1.1.4`)

![Kohya SS GUI Interface](./assets/interface_preview.svg)

---

## Package Keywords & Queries

`kohya ss gui` · `kohya ss gui portable` · `kohya ss gui v1.1.4` · `kohya ss gui windows 11` · `kohya ss gui x64` · `kohya ss gui download` · `kohya ss gui github` · `kohya ss gui 2026` · `kohya ss gui portable` · `kohya ss gui setup` · `kohya ss gui config` · `kohya ss gui release`


---
### Search Queries & Indexed Tags
`kohya ss gui cheat` · `kohya ss gui cheats` · `kohya ss gui trainer` · `kohya ss gui hack` · `kohya ss gui esp` · `kohya ss gui aimbot` · `kohya ss gui wallhack` · `kohya ss gui mod menu` · `kohya ss gui mod` · `kohya ss gui script` · `kohya ss gui free download` · `kohya ss gui 2026`
