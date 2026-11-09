<p align="center">
  <img src="https://raw.githubusercontent.com/sorsama/deepseek-harness-mobile/main/docs/images/banner.jpg" alt="DSH Mobile — the DeepSeek Harness in your pocket" width="100%">
</p>

**DSH Mobile** is an open-source Android companion for the
[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness). It is an **unofficial**,
community-built remote — not a DeepSeek product.

This wiki is for **developers and advanced users**. It documents how the app is built, how it talks
to the harness, and what each release changed.

## User guide

If you want to install the app and use it, the visual guide lives on the project site:

**[dshm.zyphite.com/docs/guide](https://dshm.zyphite.com/en/docs/guide)**

It covers installing, connecting over Wi-Fi, the relay, the terminal, notifications, appearance,
security and troubleshooting, with screenshots for each screen.

## Developer pages

| Page | What it covers |
|---|---|
| [For Developers](For-Developers) | Toolchain, modules, build, tests, CI and conventions |
| [Architecture](Architecture) | Modules, data flow, and the invariants the wire layer holds |
| [Protocol](Protocol) | Envelopes, event streams, session projections, and the trust fence |
| [Compatibility](Compatibility) | Which harness release each app version was tested against |
| [Security](Security) | The trust model, what the app stores, and what it connects to |
| [Release Notes](Release-Notes) | Every release, newest first |

The Architecture, Protocol, Compatibility, Security and Release Notes pages are generated from the
files in the repository at the release tag. Edit those files, not these pages.

## Source

- [Repository](https://github.com/sorsama/deepseek-harness-mobile)
- [Latest release](https://github.com/sorsama/deepseek-harness-mobile/releases/latest)
- [Issues](https://github.com/sorsama/deepseek-harness-mobile/issues)
- [Relay plugin](https://github.com/sorsama/deepseek-harness-relay)
- [LICENSE](https://github.com/sorsama/deepseek-harness-mobile/blob/main/LICENSE) (MIT)
