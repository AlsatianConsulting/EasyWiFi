# EasyWiFi Release Draft (GitHub)

Use this file as the release body for GitHub.

## Title

`EasyWiFi v0.1.1-rc1`

## Tag

`v0.1.1-rc1`

## Release Notes

This release continues the EasyWiFi transition to a Wi-Fi/Bluetooth-focused workflow with a web UI and improved scan stability.

### Highlights

- Wi-Fi and Bluetooth scan controls consolidated and stabilized.
- Improved AP lock/unlock behavior to preserve live state during reconfiguration.
- Better runtime transition handling between Wi-Fi-only, Bluetooth-only, and dual-scan modes.
- Browser launch behavior cleaned up to avoid duplicate windows in launcher-driven environments.
- Export flow validated for both Wi-Fi and Bluetooth metadata outputs.

### Included In This Release

- Web UI + local API workflow (`127.0.0.1:8787`)
- Wi-Fi monitor interface preparation and channel control
- Bluetooth scan pipeline with optional active enumeration
- OUI and UUID enrichment
- Watchlist management
- Metadata export outputs

### Validation Summary

- Full API smoke coverage on Raspberry Pi deployment:
- Start/stop Wi-Fi
- Start/stop Bluetooth
- Wi-Fi -> Bluetooth transition and reverse transition
- AP lock/unlock endpoints
- Watchlist add/delete
- Export generation
- Process liveness verified during transitions

### Install / Run

Build:

```bash
cargo build --release
```

Run:

```bash
easywifi
```

Or:

```bash
cargo run --release
```

Open:

```text
http://127.0.0.1:8787
```

### Notes

- Requires Linux capture tooling (`iw`, `ip`, `tshark`) and BlueZ for Bluetooth scanning.
- Elevated privileges are required for monitor-mode and packet capture operations.
- License is Apache-2.0.
