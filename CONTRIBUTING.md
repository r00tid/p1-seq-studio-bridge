# Contributing to P-1 Sequencer Studio Bridge

Thank you for helping grow controller support for **P-1 Sequencer** in **Sequins Patches**!

## Ways You Can Contribute Today (Stage 1)

This release follows a two-stage open-source plan under the **Apache License 2.0**:

- **Stage 1 (now):** Community testing, bug reports, workflow feedback, documentation improvements, and **JSON controller profiles** (no Swift toolchain required!).
- **Stage 2 (planned):** Publication of the full Swift source code under Apache License 2.0 so developers can also contribute directly to the bridge engine and Studio UI code.

### 1. Contribute a New MIDI Controller Profile

Adding support for a new hardware controller requires **JSON only**:

1. Start the bridge with the Studio UI:
   ```sh
   ./p1-controller-bridge --profile push1 --ui --open
   ```
2. Use the Studio UI and **MIDI Learn** to map your controller's pads, buttons, encoders, and LED colors, or start from `profiles/push1.json` as a reference.
3. Find your controller's exact CoreMIDI port names with:
   ```sh
   ./p1-controller-bridge --list-ports
   ```
   Leave `protected_port_patterns` empty (`[]`) in shared profiles so personal studio setups stay local.
4. Export or copy your profile JSON from `~/Library/Application Support/P-1 Controller Bridge/profiles/` and validate it cleanly:
   ```sh
   ./p1-controller-bridge --validate --profile path/to/your-controller.json
   ```
   Make sure the validator reports **0 errors** (`VALID`).
5. Test with `--dry-run` first, then on real hardware. Set `verified_on_hardware: true` only after verifying pads, buttons, encoders, LEDs, and clean exit on the physical unit.
6. Open a Pull Request adding `profiles/<your-controller>.json` with a short summary of the hardware model, firmware mode, and tested features.

> **Privacy check before submitting a PR:** Make sure your profile JSON contains no personal usernames, local machine paths, or unrelated studio MIDI port names.

### 2. Report a Bug

When opening a GitHub Issue, please include:

- Output of `./p1-controller-bridge --version`
- macOS version and Apple Silicon model
- Sequins Patches version and P-1 Sequencer version
- Hardware controller (or `--dry-run` if UI-only)
- Output of `./p1-controller-bridge --validate --profile <name>`
- Clear steps to reproduce and what you expected to happen

### 3. Suggest Features or Improvements

Ideas for new display layouts, controller workflows, profile schema improvements, or Studio UI ergonomics are always welcome in GitHub Issues or Discussions.

## License

By submitting a contribution to this repository, you agree that your contribution will be licensed under the **Apache License, Version 2.0** (see [LICENSE](LICENSE) Section 5).
