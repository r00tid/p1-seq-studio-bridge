# P-1 Sequencer Studio Bridge

Connect your **Ableton Push 1 (User Mode)** and the local **Studio UI** (`http://127.0.0.1:9077/`) to **P-1 Sequencer** running inside **Sequins Patches**.

![P-1 Sequencer Studio Bridge UI](docs/images/studio-bridge-ui.png)

## Highlights

- **Decoupled Ableton Push 1 MIDI Keyboard (`v0.2.1.33`):** Turns the upper 48 pads on Push 1 into a playable MIDI keyboard routed straight into whichever track is record-armed in Sequins Patches (`io.play` / `transport.set`, zero extra MIDI port setup, completely decoupled from P-1):
  - **Rows 0–1:** P-1 Sequencer (`VB1`–`VB16`), untouched. **Row 2:** Dark safety divider row.
  - **Rows 3–6 (32 pads):** Toggle between a **Classic 2-Octave Piano** (`C0`–`C5`) and a **Song-Key 4x8 Fourths Grid** following your live Song Key and Scale.
  - **Row 7 (control bar):** `OCT -` / `OCT +`, direct octave jump `C1`–`C4`, active-track **`REC ARM`** toggle (bright/dim red LED), and **`PIANO` / `KEY`** layout toggle. Physical **`Note`** (`CC 50`) toggles the keyboard on/off and **`Scales`** (`CC 58`) mirrors layout switching.
- **1:1 Studio UI Browser Mirror (`http://127.0.0.1:9077/`):** Real-time Push 1 mirror with exact palette colors, sounding note names across Rows 3–6, live green held-pad feedback over WebSocket, Row 7 controls, `Note`/`Scales` badges, and a protected Push 1 Keyboard inspector — plus **MIDI Learn**, JSON profile editing with hot reload, color palette inspector, and port diagnostics.
- **All Four P-1 Play Modes & Hardware-Verified LEDs:** Dedicated `5 Card` and `6 Perform` encoder pages plus hardware-verified Push 1 bi-color and RGB LEDs (`verified_on_hardware: true`) across **`PITCH`**, **`STOCHASTIC`**, **`CHORD+HARM`**, and **`MATRICEAL`**.
- **Target Mode, Audition & Auto-Open P-1 Window:** Switch `Synth`, `Patches Kit`, and `GM Drums` from Studio UI or mapped Push 1 buttons, audition pads while stopped (`0` undo entries), and automatically raise/switch the active P-1 window when changing instances (`Auto-open P-1 window`, toggleable).
- **Adaptive 3-Stage Polling (`60 / 30 / 6 Hz`):** Polls Sequins Patches at `60 Hz` during interactive bursts (`80 Hz` while waiting for an engine reply), `30 Hz` during calm playback (`-75%` RPC load), and `6 Hz` while stopped and idle (`-95%` RPC load), with `< 1 ms` instant wake on any MIDI input and a zero-allocation status parser.
- **Live Kit Pad Names & Atomic `ifRev` Co-Editing:** Detects connected `kit(...)` and `drum(kit)` targets, streams cleaned pad names into both the 4x68 Push 1 LCD and the P-1 OLED (`7.5 s` `LIVE` / `LAST BRIDGE` lease, zero song writes), and protects parallel window + Push 1 edits with atomic `ifRev` commits.
- **Safe by Design:** Opens MIDI ports by exact name only, never sends MIDI clock/start/stop, supports `protected-ports.txt` / `P1_PROTECTED_PORTS`, and clears all Push 1 LEDs and LCD rows on exit.

## Requirements

- **macOS 14 or newer** on **Apple Silicon (`arm64`)**
- **Sequins Patches `1.3.0+`** (required for the Push 1 MIDI Keyboard `io.play` and `REC ARM` `transport.set`; `1.1.0+` for core P-1 control)
- **P-1 Sequencer `v0.2.1.34+`** installed from the Sequins Patches Community (note: from Sequins Patches `1.2+`, P-1 also displays real connected drum kit pad names natively inside the plugin window without requiring the bridge)
- **Optional:** **Ableton Push 1** connected over USB (User Mode). You can also explore the Studio UI without hardware using `--dry-run --ui --open`.

> Close Ableton Live before starting the bridge with a Push 1, as only one application can drive the Push User Port at a time.

> **One-time OSC setup in Sequins Patches:** Run `patches osc listen 9000` once in Terminal (or enable OSC port `9000` in Sequins Patches Settings) so Push 1 encoders, pads, and transport controls reach Patches.

## Quickstart Installation

1. Download `P-1-Controller-Bridge-0.2.1.33-macos-arm64.zip` (`1.99 MB`) and `SHA256SUMS.txt` from GitHub Releases (the complete `P-1-Sequencer-Manual-v0.2.1.34.pdf` is also attached to the release).
   - Verified SHA-256 (`P-1-Controller-Bridge-0.2.1.33-macos-arm64.zip`):
     `0d81b33c74d2a801491f8567439ea581fa844bf9e53c6d74adc7ff7d477130ad`
2. Verify the download integrity and unpack the archive:

```sh
shasum -a 256 -c SHA256SUMS.txt
unzip P-1-Controller-Bridge-0.2.1.33-macos-arm64.zip
cd P-1-Controller-Bridge-macOS
```

3. **macOS Gatekeeper note (unsigned community binary):**
   Because this release is ad-hoc signed rather than notarized through the Apple Developer Program, macOS quarantines downloaded binaries on first launch. To allow it from Terminal:

```sh
xattr -dr com.apple.quarantine .
```

   Alternatively, double-click **`P-1 Sequencer Studio Bridge.command`**, click **Done** on the Gatekeeper dialog, and approve it in **System Settings -> Privacy & Security -> Open Anyway**.

4. Validate the bundled Push 1 profile and contracts (no MIDI, no network):

```sh
./p1-controller-bridge --validate --profile push1
```

5. Start the bridge together with the Studio UI:

```sh
./p1-controller-bridge --profile push1 --ui --open
```

6. Or try the Studio UI passively without connecting MIDI hardware:

```sh
./p1-controller-bridge --dry-run --profile push1 --ui --open
```

Press `Ctrl-C` in Terminal to stop the bridge cleanly; all Push 1 LEDs and LCD rows are cleared automatically.

### Useful CLI Commands

```sh
./p1-controller-bridge --version                     # print version
./p1-controller-bridge --list-ports                  # list CoreMIDI ports read-only
./p1-controller-bridge --validate --profile push1    # validate contracts and profile
./p1-controller-bridge --profile push1 --ui --open   # run live with Push 1 + Studio UI
./p1-controller-bridge --help                        # show all options
```

## Where Your Custom Profiles Live

The bundled `profiles/push1.json` next to the binary is never overwritten. When you save edits in the Studio UI, they are written to:

```text
~/Library/Application Support/P-1 Controller Bridge/profiles/
```

Custom profiles override bundled ones of the same name and survive every bridge update (existing Push 1 profiles migrate cleanly while keeping custom encoder sensitivities). You can also choose a custom folder with `--profiles-dir <dir>`.

## License & Open-Source Roadmap

This project is licensed under the **Apache License, Version 2.0** (see [LICENSE](LICENSE) and [NOTICE](NOTICE)).

Per Sections 7 and 8 of the Apache License 2.0, this software is provided on an **"AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND**, either express or implied, and without liability for damages arising from its use.

**Two-Stage Open-Source Release:**

- **Stage 1 (current release, `v0.2.1.33`):** Prebuilt macOS Apple Silicon binary, bundled hardware-verified Push 1 profile, color palettes, JSON contracts, Studio UI, and documentation so users can test, perform, and build new controller profiles immediately.
- **Stage 2 (planned):** Full Swift source code publication under the same Apache License 2.0.

## Contributing & Security

- Currently focused on **Ableton Push 1 (User Mode)**, with support for additional MIDI controllers planned via JSON profiles in future updates. Want to report a bug, share feedback, or help test another controller? Read [CONTRIBUTING.md](CONTRIBUTING.md).
- Curious about local-only networking and privacy guarantees, or need to report a security issue? See [SECURITY.md](SECURITY.md).
