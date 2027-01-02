# Changelog

All notable changes to **P-1 Sequencer** and **P-1 Sequencer Studio Bridge** are documented in this file across every version increment.

## v0.2.1.34 (P-1 Sequencer & User Manual) - 2027-01-02

### Added & Improved (P-1 Sequencer Community `@10` & Companion Manual)

- **Native Drum Kit Pad Names (Sequins Patches `1.2+`):** P-1 Sequencer now reads connected sample `kit`, `drum(kit)`, and `drum_machine` pad names directly via Sequins Patches' `patches.connections` (`target.drums`, `also`, `muted`/`soloed`, and `noteName()`) — working across tracks and through `strum`, `ratchet`, and `quantize` with no Studio Bridge required.
- **Target Mode & 16-Pad OLED Grid Polish:** Clicking `Patches Kit` while wired to `drum(kit)` maps `C1`–`D#2` cleanly without switching to `GM Drums`; the open 16-pad OLED grid refreshes immediately on pad rename, swap, mute, or solo.
- **Updated Companion Manual:** `P-1-Sequencer-Manual-v0.2.1.34.pdf` (`134` pages, `0` findings) attached to the `v0.2.1.33` Studio Bridge release. The macOS Studio Bridge binary itself is unchanged from `v0.2.1.33`.

## v0.2.1.33 - 2027-01-01

### Added & Improved (Full Expansion Release: v0.2.1.24 - v0.2.1.33)

- **Dockable Expansion Module — All 4 Play Modes:** Every track runs one of four preserved play modes inside the dockable Expansion chassis (`Alt+E`, `1120x640` <-> `1120x1082`), automatically opening on window open and on mode switches whenever the active track uses an Expansion mode:
  - **`PITCH`:** Fixed upper-panel Euclidean and harmonic controls (`C0`–`C7`), 8-note chord pool, 20 Step Locks + fixed note, and 21 `RANDOM` targets.
  - **`STOCHASTIC`:** `1–128` events across `NOTE`, `NOTE LENGTH`, and `VELOCITY` rows, fixed `C..B` Note Weights keyboard, `NOTES = 0%` / `RHYTHM = 0%` shipping defaults (frozen until raised), quadratic `RHYTHM` shaping, and melody-stable freeze parity even across `32/16`–`64/16` note lengths.
  - **`CHORD+HARM`:** 64 steps across 4 pages, up to 8 voices, 12 chord types x 8 voicings (`Auto`), strictly diatonic Bank A/B under `Follow Key` or any scale, 12 global User Chords (`U1`–`U12`), 2-octave keyboard, `BASS`, `SPREAD`, `STRUM`, `ARP`, and Harmony Leaders (`Esc` exits Follower selection).
  - **`MATRICEAL`:** 12 rows on 9 independent timelines (`TRIG`, `NOTE`, `INTERVAL`, `PULSES`, `VELOCITY`, `OCTAVE`, `GATE`, `PROB`, `RETRIG`, `NOTE %`, `OCT %`, `SKIP`), calm upper OLED across all 12 lanes, cobalt-blue Expansion deck bars, live `FILL` knob, safe `FILL` button (never wipes to silence at `0`), `RANDOM` all-zero/all-skip guards, `[CTRL]+Pad 10–12`, and bidirectional lane sync with Push 1.
- **Decoupled Ableton Push 1 MIDI Keyboard & 1:1 Studio UI Mirror (Studio Bridge):**
  - Turns the upper 48 pads on Ableton Push 1 into a playable MIDI keyboard routed directly to the record-armed Sequins Patches track via `io.play` / `transport.set` (Sequins Patches `1.3.0+`), completely decoupled from P-1: Rows 3–6 toggle between **Classic 2-Octave Piano** (`C0`–`C5`) and **Song-Key 4x8 Fourths Grid**, Row 2 acts as a dark safety divider, Row 7 hosts `OCT -`, `OCT +`, `C1`–`C4`, active-track **`REC ARM`**, and **`PIANO` / `KEY`**, mirrored on physical `Note` (`CC 50`) and `Scales` (`CC 58`).
  - **Studio UI (`http://127.0.0.1:9077/`):** Live 1:1 hardware mirror of the Push 1 Keyboard with sounding note names, green held-pad flash over WebSocket, Row 7 controls, `KBD`/`KEY` badges, and a protected Push 1 Keyboard inspector with live buttons and collision guards.
- **Performance Optimization (UI, WASM DSP & Studio Bridge):**
  - Plugin window frame CPU reduced by **96.1%–99.4%** across Idle and all 4 play modes; WASM audio-block fuel cut by **75.5% median / 91.0% p99** with bit-identical audio output.
  - Studio Bridge upgraded to **adaptive 3-stage polling** (`60 Hz` interactive burst, `80 Hz` waiting, `30 Hz` calm playback, `6 Hz` stopped rest, `< 1 ms` instant MIDI wake), zero-allocation status parsing, and idle WebSocket skip.
- **Studio Bridge Hardware Verification, Target Mode & Window Switching:**
  - Hardware-verified Push 1 bi-color LED palette (`verified_on_hardware: true`, `13/16` Yellow and `19/22` Green) with lossless automatic profile migration.
  - Added **Target Mode** (`Synth` / `Patches Kit` / `GM Drums`), stopped-transport **Audition (`AUD`)**, **Auto-open P-1 window** on instance select (`plugin.close` / `plugin.open`), and `■ Stop` transport label in Studio UI.
- **Shipping Defaults, Fixes & Documentation:**
  - New tracks now default to **`LENGTH = INF`** (`Length – Reset Interval`, `Steps – Pattern Steps`, `Pulses – Euclidean Hits`) while preserving existing songs bit-identically.
  - Suppressed macOS WKWebView's native `"Reload"` context menu on `Ctrl+Click` across the entire P-1 window and Expansion bay.
  - Complete User Manual (`P-1-Sequencer-Manual-v0.2.1.33.pdf`, 134 pages, 0 findings), refreshed SVG diagrams (including updated Push 1 Keyboard map), and updated module documentation.

### Packaging

- Verified macOS Apple Silicon release archive: `P-1-Controller-Bridge-0.2.1.33-macos-arm64.zip` (`1,994,012` bytes, SHA-256 `0d81b33c74d2a801491f8567439ea581fa844bf9e53c6d74adc7ff7d477130ad`), stripped system-framework-only binary with ad-hoc Apple Silicon code signature.

## v0.2.1.23 - 2026-12-31

### Improved

- **Hardened standalone webplayer rendering (`-378 KiB` smaller UI):** Cleaned up the P-1 Sequencer HTML bundle so the faceplate top bar renders identically inside sandboxed browser previews from frame 0, independent of host `<html>` attributes.
- **Upgraded interactive 30 fps demos:**
  - *Hypnotic Techno Bass* now performs real live P-1 `PULSES`, `ROTATE`, and `STEPS` changes under `[TEMP]` directly visible in the OLED (fixed synth filter, zero external filter automation) with instant snap-back on release.
  - *909 Full Kit* now runs a complete 5-track 909 techno kit (`Kick, Clap, Snare, Closed Hat, Open Hat`) from bar 1 with live Kick and Hi-Hat `[MUTE]` breaks, followed by a live `[TEMP]` Kick `PULSES` build (`6 -> 8 -> 10 -> 12 -> 14 -> 16`) and instant snap-back back into the full groove.

### Packaging

- Verified macOS Apple Silicon release archive: `P-1-Controller-Bridge-0.2.1.23-macos-arm64.zip` (`1,764,627` bytes, SHA-256 `9183d8c6fa826d7d9200028069360989a4b099305c33521b260a64a6b34182d8`), stripped system-framework-only binary with ad-hoc Apple Silicon code signature.

## v0.2.1.22 - 2026-12-30

### Added & Improved

- **Ultra-clean 1-click `TARGET MODE` menu (`224 px`):** Simplified top-bar target selector offering `Synth`, `Patches Kit`, `GM Drums`, and `Audition` in one click, with an inline `Keep Notes` / `Map Tracks` safeguard only when existing melodies would be overwritten.
- **Snapping Drum `PITCH` Knob:** In `Patches Kit` and `GM Drums` mode, turning the `PITCH` knob now snaps directly onto playable drum pads with zero silent semitones in between.
- **Frameless centered bottom bar & `Keep` action:** Crisp frameless typography without white bars or boxes — `MUTE MODE` displays green `Active` and blue `Mute` indicator dots, `TEMP MODE` uses a clear contextual `Keep` action instead of `Commit`, and `TARGET MODE` confirmations sit centered.
- **Hardware visual polish & unified branding:** Final `P-1 Sequencer` faceplate logo, 4 real 3D brass screws rendered on the `PITCH` module in Blender Cycles, unified `P-1 Sequencer Studio Bridge` browser title and documentation, and 5 built-in 30 fps interactive device demos (including mid-loop live `[MUTE]` and `[TEMP]` snap-back demonstrations).

### Packaging

- Verified macOS Apple Silicon release archive: `P-1-Controller-Bridge-0.2.1.22-macos-arm64.zip` (`1,764,735` bytes, SHA-256 `2fceb6dd02c772fe509ef9ec4f7ccd1aef977f603c54c0075c8d9ce88091d993`), stripped system-framework-only binary with ad-hoc Apple Silicon code signature.

## v0.2.1.21 - 2026-12-30

### Added

- **3-Way Target Mode (`Synth` / `Patches Kit` / `GM Drums`):** Top-bar target mode selector with 1-click atomic setup for sample kits (`C1-D#2`), all 15 independent voices of `drum(kit)` (Track 9 mapped to Claves), and melodic synth tracks, including melody protection and a zero-write `Display only` option.
- **Audition on Turn:** Live pad and pitch audition while stopped when turning `PITCH` or clicking Track Pads 1-16 (toggleable via the Target Mode popover or the clickable `AUD` OLED badge), automatically muted during playback with zero undo entries.
- **OLED 16-Pad Overview & Live Kit Pad Names:** Native 4x4 hardware pad grid inside the P-1 OLED with inline pad renaming, paired with live `kit(...)` pad name streaming from Studio Bridge (`visual("kit_pads")`, CRC-24 integrity checks, zero song writes, and a `7.5 s` `LIVE` / `LAST BRIDGE` freshness lease).
- **Redesigned Hardware Top Bar:** 2x Blender Cycles hardware top bar with compact gear Options button, Target Mode selector, and Follow Key indicator.
- **Host-atomic co-writer safety (`ifRev` + 3-way merge + Quiesce Lease):** All Studio Bridge table commits and `Map Kit` operations now commit atomically with `ifRev` revision guards and exclusive apply-lease coordination so editing in the P-1 window and on Push 1 never overwrite each other.
- **Atomic `Map Kit` commit & melody guard:** Rebuilt `Map Kit` and `runAutoMap` around a single validated `ifRev` commit with mandatory readback verification across base tracks and active cycles, while preserving existing melodies, GM mappings, and intentional synth selections across reconnects.
- **Deterministic Push view confirmation (`view_ack`):** Verifies regular Push view commands against P-1 Sequencer's `view_ack` execution counter so Push navigation stays reliable alongside Audition on Turn.
- **Expanded drum target detection:** Detects `drum(kit)` GM drum synths alongside `kit(...)` sample kits, preserves full pad metadata (`totalPadCount`, unreachable/shared keys), and matches P-1 Sequencer's exact note-output port whitelist (`pitch`, `gate`, `trig`, `vel`).

### Changed

- **Product naming:** Standardized public naming to **P-1 Sequencer** and **P-1 Sequencer Studio Bridge** across plugin, documentation, and release metadata.

## v0.2.1.20 - 2026-12-30

### Added

- **Standalone macOS Apple Silicon release (`macos-arm64`)**: Self-contained Studio Bridge binary, Studio UI (`studio-ui.html`), JSON contracts, Ableton RGB-128 palette, bundled Ableton Push 1 profile, Apache 2.0 license, and SHA-256 checksum manifest.
- **Live Step-Lock OLED & 4x68 hardware LCD readouts**: Holding a step pad (`[CTRL]` + step) shows a large live value readout, yellow value bar, and `LOCK` badge in the P-1 OLED and on the Push 1 hardware display across rhythm, pitch, random, and free-time views.
- **Double-tap reset for locked steps**: Quickly double-tapping a locked (orchid) step pad in `Steps` / `Pulses` view clears its step locks, pulse, and retrigger back to default with zero tap-1 latency and clean single-gesture undo.
- **Studio UI (`http://127.0.0.1:9077/`)**: Loopback-only web console with live Push 1 mirror, real-time LCD preview, MIDI Learn, profile editor, live hot reload, and drum kit mapping (`Map Kit 1-N`).
- **Automatic drum kit mapping & fader-linked controls**: Maps tracks 1-N to reachable drum kit pads and links `LEVEL` and `TEMPO` directly to real host faders and song tempo with single-step undo history.

### Safety & Packaging

- Passive Sequins Patches connection (`passive: true`), exact CoreMIDI port matching, zero MIDI clock output, and user-configurable port protection (`protected-ports.txt` / `P1_PROTECTED_PORTS`).
- Clean shutdown on `Ctrl-C` / `SIGTERM` / `SIGHUP`: clears all LEDs and LCD rows and returns Push 1 to Live mode.
- Stripped release binary with system-framework-only linkage (`/System/Library/` and `/usr/lib/`) and ad-hoc Apple Silicon code signature.
