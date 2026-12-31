# Changelog

All notable changes to **P-1 Sequencer** and **P-1 Sequencer Studio Bridge** are documented in this file across every version increment.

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

- 120 Hz passive Sequins Patches connection (`passive: true`), exact CoreMIDI port matching, zero MIDI clock output, and user-configurable port protection (`protected-ports.txt` / `P1_PROTECTED_PORTS`).
- Clean shutdown on `Ctrl-C` / `SIGTERM` / `SIGHUP`: clears all LEDs and LCD rows and returns Push 1 to Live mode.
- Stripped release binary with system-framework-only linkage (`/System/Library/` and `/usr/lib/`) and ad-hoc Apple Silicon code signature.
