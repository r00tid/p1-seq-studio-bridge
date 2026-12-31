# P-1 Sequencer Studio Bridge

Connect your **Ableton Push 1 (User Mode)** and the local **Studio UI** (`http://127.0.0.1:9077/`) to **P-1 Sequencer** running inside **Sequins Patches**.

![P-1 Sequencer Studio Bridge UI](docs/images/studio-bridge-ui.png)

## Highlights

- **Live Kit Pad Names in the P-1 OLED (`v0.2.1.23`):** Automatically detects connected `kit(...)` and `drum(kit)` targets, cleans up sample filenames, and streams up to 16 pad names live into the P-1 OLED and 16-pad grid with zero song writes, zero undo entries, and an automatic `7.5 s` freshness lease (`LIVE` vs. `LAST BRIDGE`).
- **Safe Co-Editing with Atomic `ifRev` & Apply Lease (`v0.2.1.23`):** Every bridge table write and `Map Kit` action uses host-atomic `ifRev` revision checks with 3-way merge and exclusive apply-lease coordination so editing in the P-1 window and on Push 1 never overwrite each other.
- **120 Hz passive connection:** Reads Sequins Patches passively (`session.hello` with `passive: true`), never injects MIDI clock or transport leaks, and sends control input cleanly over local OSC with verified Push view acknowledgements (`view_ack`) alongside P-1 Audition on Turn.
- **4x68 hardware LCD:** Exact 4x17 segment alignment (8 cells of 8 characters) with plain-English parameter names, formatted values, live Step-Lock readouts, touch help lines, and target badges.
- **16 step & track pads:** RGB color parity with the P-1 window, 680 ms pulse modulation, hit flashes, and **double-tap reset** for locked steps.
- **Local Studio UI (`http://127.0.0.1:9077/`):** Real-time Push 1 hardware mirror, interactive **MIDI Learn**, JSON profile editor with live hot reload, color palette inspector, and port diagnostics.
- **Zero-config Push 1:** Ships with a ready-to-use `push1.json` profile for Ableton Push 1 (User Mode), plus atomic drum kit mapping and fader-linked `LEVEL` / `TEMPO` controls.
- **Safe by design:** Opens MIDI ports by exact name only, supports user-defined port protection (`protected-ports.txt` / `P1_PROTECTED_PORTS`), and clears all LEDs and LCD lines on exit.

## Requirements

- **macOS 14 or newer** on **Apple Silicon (`arm64`)**
- **Sequins Patches `1.1.0+`**
- **P-1 Sequencer `v0.2.1.23+`** installed from the Sequins Patches Community
- **Optional:** **Ableton Push 1** connected over USB (User Mode). You can also explore the Studio UI without hardware using `--dry-run --ui --open`.

> Close Ableton Live before starting the bridge with a Push 1, as only one application can drive the Push User Port at a time.

> **Upgrade note:** P-1 Sequencer `v0.2.1.23` and Studio Bridge `v0.2.1.23` are designed to run together. If an older bridge (`< v0.2.1.21`) is connected, P-1 Sequencer safely pauses 16-track top-bar target applies until the bridge is updated or stopped.

## Quickstart Installation

1. Download `P-1-Controller-Bridge-0.2.1.23-macos-arm64.zip` (`1.76 MB`) and `SHA256SUMS.txt` from GitHub Releases.
   - Verified SHA-256 (`P-1-Controller-Bridge-0.2.1.23-macos-arm64.zip`):
     `9183d8c6fa826d7d9200028069360989a4b099305c33521b260a64a6b34182d8`
2. Verify the download integrity and unpack the archive:

```sh
shasum -a 256 -c SHA256SUMS.txt
unzip P-1-Controller-Bridge-0.2.1.23-macos-arm64.zip
cd P-1-Controller-Bridge-macOS
```

3. **macOS Gatekeeper note (unsigned community binary):**
   Because this release is ad-hoc signed rather than notarized through the Apple Developer Program, macOS quarantines downloaded binaries on first launch. To allow it from Terminal:

```sh
xattr -dr com.apple.quarantine .
```

   Alternatively, run it once, click **Done** on the Gatekeeper dialog, and approve it in **System Settings -> Privacy & Security -> Open Anyway**.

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

Custom profiles override bundled ones of the same name and survive every bridge update. You can also choose a custom folder with `--profiles-dir <dir>`.

## License & Open-Source Roadmap

This project is licensed under the **Apache License, Version 2.0** (see [LICENSE](LICENSE) and [NOTICE](NOTICE)).

Per Sections 7 and 8 of the Apache License 2.0, this software is provided on an **"AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND**, either express or implied, and without liability for damages arising from its use.

**Two-Stage Open-Source Release:**

- **Stage 1 (current release, `v0.2.1.23`):** Prebuilt macOS Apple Silicon binary, bundled Push 1 profile, color palettes, JSON contracts, Studio UI, and documentation so users can test, perform, and build new controller profiles immediately.
- **Stage 2 (planned):** Full Swift source code publication under the same Apache License 2.0.

## Contributing & Security

- Currently focused on **Ableton Push 1 (User Mode)**, with support for additional MIDI controllers planned via JSON profiles in future updates. Want to report a bug, share feedback, or help test another controller? Read [CONTRIBUTING.md](CONTRIBUTING.md).
- Curious about local-only networking and privacy guarantees, or need to report a security issue? See [SECURITY.md](SECURITY.md).
