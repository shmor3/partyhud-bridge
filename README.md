# partyhud bridge

The desktop companion app for [partyhud.com](https://partyhud.com) — a Discord voice overlay for OBS streamers.

This repo distributes the **bridge** binary (Windows + macOS). The bridge connects to your local Discord client, reads voice channel state, and forwards it to your partyhud overlay so the visualization on stream stays in sync with who's actually talking.

## Download

Grab the latest installer for your platform from the **[Releases page](../../releases/latest)**.

| Platform | File |
|---|---|
| Windows 10 / 11 | `partyhud-bridge-win.exe` (NSIS installer) |
| macOS 11+ (Intel + Apple Silicon) | `partyhud-bridge-mac.dmg` (universal binary) |

> macOS first launch: the binary is **not yet signed** with an Apple Developer ID. On first open, Gatekeeper will warn that the app is from an unidentified developer. To bypass: right-click (or Control-click) the app → **Open** → confirm. You only need to do this once.

## Quick install

1. Sign in at [partyhud.com](https://partyhud.com) and copy your **session token** from the Settings page.
2. Download + install the bridge for your platform from [Releases](../../releases/latest).
3. Launch the app, paste the session token, click **Connect**.
4. Open any voice channel in Discord. The bridge picks it up automatically and your overlay starts showing live participants.
5. Keep the bridge window open (minimize is fine) while you stream.

That's it. The bridge runs locally — your Discord credentials never leave your machine. The token you paste in is a partyhud session token, not a Discord one.

## Why a desktop app?

Discord's real-time voice events (who joined, who's speaking, who's muted) are only exposed via local RPC — there's no cloud API for it. The bridge is the local piece that listens to those events and forwards them to your partyhud overlay. Without the bridge running, the overlay shows nothing.

## What it talks to

| Connection | What for |
|---|---|
| Local Discord client (RPC over IPC) | Read voice state |
| `wss://partyhud.com/ws/voice` | Forward events to your overlay |

That's it. No analytics, no telemetry, no third-party services.

## Updating

Re-run the latest installer over the old one. Bridge state (your session token) survives upgrades. There's no auto-updater in v1; check this page periodically or watch the repo for new releases.

## Support

- **Setup help**: [partyhud.com/settings](https://partyhud.com/settings)
- **Email**: <support@partyhud.com>

## License

[Proprietary](./LICENSE). Binary licensed for personal use by active partyhud.com subscribers (including trial users). No redistribution, no reverse engineering, no derivative works. See LICENSE for full terms.

---

## For developers / source code

This repo contains binaries and docs only. The source code lives in a private repository — we'll consider opening it up once the product is more mature.
