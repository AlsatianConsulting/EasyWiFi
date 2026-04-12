# EasyWiFi

EasyWiFi is a Linux Wi-Fi and Bluetooth metadata collection and analysis app.

Current architecture:
- Rust backend (`easywifi`) with local HTTP API (`127.0.0.1:8787`)
- Web UI in `lovableUI/` served by the backend

The project is focused on:
- Wi-Fi scanning and channel control
- Bluetooth scanning and optional active service enumeration
- AP/client/device metadata views
- Export of collected metadata

It does not include SDR toolchains or GeoIP/GPS analysis.

## Features

- Wi-Fi
- Monitor-mode interface selection
- Lock channel or hop channels
- AP and client discovery with live details
- OUI/vendor enrichment
- AP/client lock actions from details panels

- Bluetooth
- Controller selection
- Passive device survey
- Optional active service scan (with warning/status)
- UUID and manufacturer resolution

- UI / workflow
- Web-based UI with tabbed AP / Clients / Bluetooth views
- Per-table column visibility control
- Watchlist management
- 720x720-friendly layout behavior

- Export
- Wi-Fi metadata export to JSON
- Bluetooth metadata export to JSON

## Requirements

- Linux
- Rust toolchain (stable)
- System tools: `iw`, `ip`, `tshark`
- BlueZ tools/services for Bluetooth scanning
- Browser for UI (`http://127.0.0.1:8787`)

For capture operations, run with sufficient privileges (sudo/polkit/capabilities as configured in your environment).

## Build From Source

```bash
cd /path/to/EasyWiFi
cargo build --release
```

Binary output:
- `target/release/easywifi` (main app)
- `target/release/easywifi-helper` (privileged helper)

## Run

From source tree:

```bash
cargo run --release
```

If installed system-wide:

```bash
easywifi
```

UI endpoint:

```text
http://127.0.0.1:8787
```

## Project Layout

- `src/webui.rs`: web server + API state/control paths
- `src/capture/mod.rs`: Wi-Fi interface prep, capture, channel control
- `src/bluetooth/mod.rs`: Bluetooth scan and enrichment pipeline
- `src/model/`: shared runtime data models
- `src/settings.rs`: persisted settings and scan config
- `src/oui/`: OUI lookup/update logic
- `lovableUI/src/`: web frontend source
- `packaging/`: packaging scripts/assets

## License

Licensed under Apache License 2.0.

See [LICENSE](LICENSE).
