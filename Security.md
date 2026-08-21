Read this before you expose a harness to your network. The canonical document is
[`docs/SECURITY.md`](https://github.com/sorsama/deepseek-harness-mobile/blob/main/docs/SECURITY.md);
this page is the same trust model stated for someone about to tap **Scan network**.

There are now two ways to connect, with different answers to "who is allowed in", which is why the
app makes you pick one rather than choosing for you. Everything in this section describes
**local-network mode**; [relay mode](Relay) is covered below.

## The thing that is true either way

The harness is a coding agent. It runs shell commands, reads and writes files, and can install
software on the machine it runs on. **Anything that can reach it can do all of that.** Neither mode
grants a lesser tier of access; they differ only in what has to be true before someone gets it.

## The harness has no authentication

`dsh web` serves plain HTTP with a *trust fence*, not authentication:

- Every `/api` request is accepted only when its `Host` header is loopback or a configured trusted
  authority. When the server binds `0.0.0.0`, it auto-derives and trusts its own LAN IP literals.
- There are **no tokens, no cookies, no TLS, no pairing**.

What follows from that:

> Any device on the same network can send requests with a trusted `Host` and drive the agent —
> including running commands on the host computer.

The trust fence stops a browser on another site from driving your harness. It does not stop a device
on your LAN. Treat "the harness is on the network" as equivalent to "everyone on this network can
run commands on my computer".

Practically:

- Only bind `0.0.0.0` on networks you fully trust — your home network, your own lab. **Never** on
  public, guest, hotel, or conference Wi-Fi.
- If you only want to use the app, prefer `adb reverse` over USB: the harness stays on loopback and
  nothing is exposed. See [Getting Started](Getting-Started).
- DSH Mobile shows a warning banner whenever you connect to a non-loopback host, on purpose.

## Relay mode

[`dsh-relay`](Relay) is a harness plugin that adds the layer the harness itself says it lacks. The
harness keeps its loopback bind; a second listener in front of it terminates TLS, checks a
credential, and forwards — so a relay that fails to start leaves the harness *unreachable*, never
open.

What that changes:

- **A real credential.** A bearer token, issued once at pairing, sent on every `/api` call and both
  event streams. The relay keeps only a keyed hash of it, and stores it on the phone encrypted with
  an Android Keystore key.
- **Encryption with the key pinned**, rather than trusting a certificate authority.
- **Per-device revocation**, and a "sign out everywhere" that invalidates every token at once.

What it does not change: signing in still grants the same power as a shell on that computer.

Its honest limits, all stated in the app at the moment they matter:

- **Typed pairing is trust on first contact.** A scanned QR carries the relay's key; a typed address
  does not, so the first certificate offered is accepted. Scan when you can.
- **A relay running `tls: off`** sends the token in the clear.
- **Source-address grants** (`compat.addressGrants`) are a bridge for DSH Mobile 0.5.0, which could
  not hold a token. An address is not authentication. Turn them off once your clients are on 0.8.0.

## What stays loopback-only

Some surfaces are refused for network clients by harness design, and the app shows them read-only
with a banner rather than pretending: settings, credentials, model discovery, host directory pickers
and file opening, and agent-preset authoring. See [Compatibility](Compatibility).

Note what this does *not* include: a network client can still send prompts, approve permission
requests, and change the permission preset. The fence limits configuration, not agency.

## What the app stores

- Remembered host addresses (host, port, display name, last-seen version, working directory) and your
  app preferences — in app-private storage only.
- **No session content is persisted to disk.** Transcripts live in memory and are re-fetched from the
  harness on connect.
- Clear the stored addresses with **Settings → Data → Forget remembered harnesses**.

The app permits cleartext HTTP because the harness serves plain HTTP. That is a necessity of the
protocol, not a preference.

## What the app connects to

Every connection is to a LAN endpoint you entered or picked from a scan, with one exception:

- **The update check.** On start the app asks `api.github.com` for this repository's latest release,
  over HTTPS, so it can tell you when a newer APK exists. It sends nothing identifying beyond what any
  HTTPS request carries, and it is the only request that leaves your network. Turn it off at
  **Settings → About → Check for updates**.
- **Scanning** probes only your own device's IPv4 /24, and only with a TCP connect followed by the
  harness's own `host.describe`.

There is no analytics, no crash reporting, and no telemetry of any kind.

## Reporting a vulnerability

Report security issues **privately** — either
[Report a vulnerability](https://github.com/sorsama/deepseek-harness-mobile/security/advisories/new)
on the repository's Security tab, which keeps the report and the discussion private on GitHub, or
email **sor@zyphite.com**. Please do not open a public issue for a vulnerability.

Include what an attacker can do, the steps to reproduce it, the app and harness versions, and how
the app was connected. The harness having no authentication is the documented model described above,
so that on its own does not need reporting — a way around the trust fence does.

## What would actually fix this

The gaps are upstream, in the harness, and are tracked as issues on this repository:

1. An authentication layer (pairing token) on the web server.
2. An explicit `--lan` flag — the CLI currently blocks `--host 0.0.0.0`, which is why LAN mode needs a
   patch at all.
3. mDNS advertisement, for zero-touch authenticated discovery instead of a subnet sweep.
