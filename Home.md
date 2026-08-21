<p align="center">
  <img src="https://raw.githubusercontent.com/sorsama/deepseek-harness-mobile/main/docs/images/banner.jpg" alt="DSH Mobile — the DeepSeek Harness in your pocket" width="100%">
</p>

**DSH Mobile** is an open-source Android companion for the
[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness). The harness runs on your
computer and serves a web GUI to `127.0.0.1`; this app speaks the same `/api` protocol from your
phone over your local network, so you can drive sessions, review plans and goals, answer approvals
and questions, and be notified when the harness needs you or finishes.

It is an **unofficial**, community-built remote — not a DeepSeek product.

## Start here

| If you want to… | Go to |
|---|---|
| Install it and get connected | **[Getting Started](Getting-Started)** |
| Understand the connect screen, scanning, auto-connect | **[Connecting](Connecting)** |
| Reach the harness safely, with a credential | **[Relay](Relay)** |
| Reach the harness over Wi-Fi without one | **[LAN Mode](LAN-Mode)** |
| Fix a connection the app just refused | **[Troubleshooting](Troubleshooting)** |
| Know what every screen does | **[Feature Tour](Feature-Tour)** |
| Understand the trust model before opening a port | **[Security](Security)** |
| Build it, test it, contribute | **[For Developers](For-Developers)** |

## At a glance

| | |
|---|---|
| Platform | Android 8.0+ (minSdk 26), Kotlin + Jetpack Compose |
| Talks to | DeepSeek Harness `0.1.0-rc.5` (see [Compatibility](Compatibility)) |
| Transport | Plain HTTP + two downlink WebSockets on your LAN — no cloud, no account |
| Latest release | [Releases](https://github.com/sorsama/deepseek-harness-mobile/releases/latest) · [Release Notes](Release-Notes) |
| Languages | 11, RTL aware — English, 中文, हिन्दी, Español, Français, العربية, বাংলা, Português, Русский, اردو, ไทย |
| License | [MIT](https://github.com/sorsama/deepseek-harness-mobile/blob/main/LICENSE) |

## What it looks like

| Connect | Chat | Trajectory |
|:--:|:--:|:--:|
| <img src="https://raw.githubusercontent.com/sorsama/deepseek-harness-mobile/main/docs/images/home.png" width="240" alt="Connect screen: recent harnesses with live reachability, discovery, manual entry and auto-connect toggles"> | <img src="https://raw.githubusercontent.com/sorsama/deepseek-harness-mobile/main/docs/images/chat.png" width="240" alt="Chat: streamed turns with per-tool icons, tool cards, goal dock and composer"> | <img src="https://raw.githubusercontent.com/sorsama/deepseek-harness-mobile/main/docs/images/trajectory.png" width="240" alt="Trajectory: a per-turn ledger with usage totals"> |
| Remembered harnesses with live reachability, LAN discovery, manual `host:port`, auto-connect. | Streamed turns, a glyph per tool, expandable tool cards, permission picker. | The same session as a per-turn ledger with usage totals. |

## Before you open a port

The harness has **no authentication**. Its only gate is a `Host`-header trust fence, and when it
binds `0.0.0.0` it trusts its own LAN IP literals — so anyone on that network can drive the agent,
including running commands on the host computer. Only use LAN mode on networks you trust, and read
**[Security](Security)** first. The app repeats this warning on the connect screen for the same
reason.

## Canonical documents

The wiki is the task-shaped guide. The precise technical documents live in the repository and are
the source of truth:

- [`docs/ARCHITECTURE.md`](https://github.com/sorsama/deepseek-harness-mobile/blob/main/docs/ARCHITECTURE.md) — module layout, data flow, invariants
- [`docs/PROTOCOL.md`](https://github.com/sorsama/deepseek-harness-mobile/blob/main/docs/PROTOCOL.md) — envelopes, projections, handshake, trust fence
- [`docs/SECURITY.md`](https://github.com/sorsama/deepseek-harness-mobile/blob/main/docs/SECURITY.md) — trust model in full
- [`docs/COMPATIBILITY.md`](https://github.com/sorsama/deepseek-harness-mobile/blob/main/docs/COMPATIBILITY.md) — version matrix, loopback-only surfaces
- [`harness/README.md`](https://github.com/sorsama/deepseek-harness-mobile/blob/main/harness/README.md) — LAN setup and troubleshooting
- [`CONTRIBUTING.md`](https://github.com/sorsama/deepseek-harness-mobile/blob/main/CONTRIBUTING.md) · [`CHANGELOG.md`](https://github.com/sorsama/deepseek-harness-mobile/blob/main/CHANGELOG.md)
