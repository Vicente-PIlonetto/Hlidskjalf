**English** · [Português (Brasil)](README.pt-BR.md)

# Hliðskjálf · ᚼᛚᛁᚦᛋᚴᛁᛅᛚᚠ

**One mouse and keyboard for Windows and Linux.**

> In Norse mythology, **Hliðskjálf** ("gate tower" or "seat of the portal") is Odin's throne, from which he sees all the worlds. From here you control all your screens. Pronounced roughly **"HLITH-skyalv"**.

Hliðskjálf connects computers over the network. Push the cursor past a chosen screen edge and you are controlling the other computer; to come back, cross the return edge or press the configured shortcut. Connections are approved with the ID shown on the controlled computer, so nobody has to copy certificates by hand.

![Hliðskjálf home screen on Windows](docs/images/windows-ui-preview.png)

*Preview of the Windows interface with sample data.*

## Overview

Hliðskjálf is a software KVM: a keyboard and mouse shared between machines without extra hardware. The main path is a Windows PC controlling a Linux machine running Wayland, with Hyprland as the most tested compositor. It is written in Rust and is in early development; the current release is 0.1.1.

## Motivation

Hliðskjálf is built for a specific desk: a Windows machine next to a Linux desktop running Wayland, where an ordinary app cannot simply capture or inject input. The two machines talk directly over an authenticated connection, with no central server in between.

## Features

- **Portals.** Pick the monitor and the edge where the cursor crosses into the other machine. The editor shows the computers' positions before you cross, and redraws when Windows reports a new monitor layout.
- **Pairing by ID.** Type the Linux machine's ID on Windows and approve the request on Linux.
- **Clipboard.** Share text, and copy images from Windows to Linux.
- **Audio.** Hear on Windows the sound playing on Linux.
- **Background mode.** Close the window and stay connected from the tray icon. Hliðskjálf can also start with Windows.
- **Windows as a receiver.** Another Windows PC, or the Linux app, can control this PC by ID; turn it on in **Settings**.
- **Linux controls Windows.** In the Linux app, pair with the Windows ID, choose the monitor and edge, and turn on **Connect through the portal**.
- **Automatic language.** The Windows app uses Brazilian Portuguese when that is the system language, and English otherwise.

### Portals

Choose the edge of the Windows monitor that leads to Linux.

![Portal setup between Windows and Linux](docs/images/windows-portals.png)

### Settings

Mouse, keyboard, return shortcut, startup, clipboard and audio in one place.

![Hliðskjálf settings on Windows](docs/images/windows-settings.png)

## Installation

You need a **Windows x64** machine and a **Linux machine with Wayland** on the same network. The Linux receiver has been tested on **Hyprland**. Pairing by ID finds the Linux machine on the local network; Tailscale is optional for machines on different networks.

1. **On Linux:** build and install with `./scripts/install.sh` (requires Rust and the GTK development libraries), open the app and copy the ID shown in **Settings**.
2. **On Windows:** download the installer (`Hlidskjalf-Setup-*.exe`) from [Releases](https://github.com/Vicente-PIlonetto/Hlidskjalf/releases), install and open Hliðskjálf. Type the Linux ID and click **Pair**.
3. **On Linux:** check the request and click **Allow**. Then, on Windows, open **Portals** and choose the monitor and edge.

Release 0.1.1 contains only the Windows installer. The release workflow also packages a Linux tarball (`hlidskjalf-<version>-linux-x86_64.tar.gz`) for later tags; until then, Linux is installed from source as above.

Firewall ports used: **UDP 24800** (QUIC session), **TCP 24801** (pairing) and **UDP 24802** (local discovery). The [installation guide](installers/windows/README.md) (in Portuguese) covers manual pairing, the Windows receiver and the firewall rules.

## Technology stack

| Area | Choice |
| --- | --- |
| Language | Rust 2021 (toolchain pinned to 1.88), Tokio, `tracing`, `thiserror`/`anyhow` |
| Transport | QUIC with `quinn` and `rustls`, mutual TLS with pinned self-signed certificates (`rcgen`) |
| Wire format | Versioned protocol crate, serialized with `postcard` |
| Linux input | Wayland virtual pointer and keyboard protocols, Hyprland integration |
| Windows input | Native capture and injection with per-monitor DPI awareness |
| UI | Windows: HTML/CSS/JS in `wry` (WebView2) with `tao` and a Win32 tray icon. Linux: native GTK window |
| Packaging | NSIS installer for Windows, shell install script and systemd user service for Linux |
| CI | GitHub Actions: fmt, clippy with `-D warnings`, tests on Windows and Ubuntu, `cargo audit` and `cargo deny`, tagged releases |

An earlier Electron front end is still in the repository (`electron/`, `package.json`).

## Architecture

```text
crates/
  hlidskjalf-proto          versioned wire protocol, no I/O
  hlidskjalf-core           platform-neutral state and portal layout
  hlidskjalf-input          input and peer traits shared by the platforms
  hlidskjalf-input-windows  Windows capture, injection, DPI and edges
  hlidskjalf-input-linux    Wayland capture and injection, Hyprland support
  hlidskjalf-net            QUIC transport, identities and sessions
  hlidskjalf-vylink         optional VyLink membership adapter
  hlidskjalf-daemon         hlidskjalfd: owns input and transport
  hlidskjalf-cli            hlidskjalf: identity, pairing, connect and portal commands
  hlidskjalf-ui             web UI, Windows and Linux shells, tray, clipboard
  hlidskjalf-desktop        desktop entry point and assets
```

Decisions worth knowing about:

- **The UI and input are separate processes.** The daemon owns input and the network; the window is just a client. A UI crash or a slow render cannot freeze the cursor.
- **Fail safe.** If the link drops, a 300 ms heartbeat timeout ends the session and local input comes back. The project rule is that local control must be restored in under 500 ms after any failure.
- **No central server.** Each device has its own key pair and certificate. Peers authenticate each other with mutual TLS against the pinned certificate exchanged during pairing; the private key never leaves the device.
- **Platform code behind traits.** `hlidskjalf-core` never imports Windows or Wayland code, so the protocol and layout logic can be tested without hardware. Portal crossing is pure geometry, with tests for side-by-side, stacked, mismatched and negative-coordinate monitor layouts.

More in [docs/architecture.md](docs/architecture.md), [docs/protocol.md](docs/protocol.md), [docs/threat-model.md](docs/threat-model.md) and the [ADRs](docs/adr/).

## Building from source

- **Linux:** `./scripts/install.sh` builds the workspace in release mode and installs the binaries, desktop entry and user service under `~/.local`.
- **Windows:** `scripts\build-windows.bat` (requires Rust, Visual Studio C++ Build Tools and NSIS). The installer is written to `dist\windows-native\`.

## Testing

```sh
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

CI runs the same checks on Windows and Ubuntu. The tests cover the protocol, portal geometry and the network layer, including integration tests for media sessions, returning control to the local machine and migrating identities from the project's former name. See [CONTRIBUTING.md](CONTRIBUTING.md) for the workflow.

## Known limitations

- Early development. The main flow is Windows → Linux/Wayland; Hyprland is the most tested compositor and other Wayland environments may need adjustments.
- The Linux receiver needs a compositor that exposes the virtual input protocols; it exits with a message if it does not.
- A Windows receiver accepts mouse, keyboard (including dead keys) and clipboard text; audio and images are not sent to a Windows receiver yet.
- Windows running as administrator do not receive input from a non-elevated app, and the lock screen or UAC prompt returns control to the source computer.
- Machines running different versions must be updated together to find each other by ID.

## Name

The project used to be called **Vortal**. Installing this version migrates the identity, pairings and settings from the previous one automatically.

| Form | Spelling |
|---|---|
| Old Norse | Hliðskjálf |
| Younger Futhark | ᚼᛚᛁᚦᛋᚴᛁᛅᛚᚠ |
| Without diacritics (code and files) | `hlidskjalf` |

## License

Apache-2.0 or MIT, at your option. See [LICENSE-APACHE](LICENSE-APACHE) and [LICENSE-MIT](LICENSE-MIT).
