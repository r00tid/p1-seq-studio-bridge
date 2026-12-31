# Security & Privacy Policy

## Local-Only Architecture

P-1 Sequencer Studio Bridge is designed to run **100% locally** on your Mac:

- **Loopback-only Studio UI:** When started with `--ui`, the built-in web server binds strictly to `127.0.0.1` (default port `9077`) and protects write endpoints with a per-session token. It is never exposed to your local network or the internet.
- **Local DAW communication only:** State inspection uses the local Sequins Patches Unix domain socket (`~/Library/Application Support/Sequins Patches/run/patchesd.sock`), and control messages default to loopback OSC (`127.0.0.1:9000` / `9001`).
- **Zero telemetry and zero cloud connections:** The bridge sends no analytics, crash reports, update checks, or outbound network traffic of any kind.
- **Safe MIDI handling:** MIDI ports are matched strictly by exact port name, no MIDI clock or transport start/stop messages are emitted, and you can permanently block any MIDI ports via `~/Library/Application Support/P-1 Controller Bridge/protected-ports.txt` or the `P1_PROTECTED_PORTS` environment variable.
- **No external runtime dependencies:** The macOS Apple Silicon binary links exclusively against Apple system frameworks (`/System/Library/` and `/usr/lib/`).

## Verifying Releases

Every official release tarball ships with a `SHA256SUMS.txt` manifest. Verify the archive before unpacking:

```sh
shasum -a 256 -c SHA256SUMS.txt
```

## Reporting a Vulnerability

If you discover a security or privacy issue in P-1 Sequencer Studio Bridge or the Studio UI:

1. **Please do not open a public issue** with exploit details before a fix is available.
2. Report it privately using GitHub's **Security -> Report a vulnerability** (Private Vulnerability Reporting) tab on this repository.
3. Include the bridge version (`./p1-controller-bridge --version`), your macOS version, steps to reproduce, and any relevant impact details.

We will acknowledge reports promptly and coordinate a fix before public disclosure.
