# BestHubs

**One tap to connect. Reach the whole internet.**

[简体中文](README.zh-CN.md) · [Changelog](CHANGELOG.md)

BestHubs is a pure VPN client — nothing else bolted on. Four tabs
(Home / Config / Data / Mine), one selected node at any moment, and a
connection state that tells the truth: if the tunnel is not really up,
the home screen says "not connected".

> **Status:** internal trial. BestHubs is not yet open for public
> download. This repository publishes the source for review and
> self-building; release builds are distributed through the official
> website only, not through GitHub Releases.

## Highlights

- **One node, always.** Exactly one node is selected at any time.
  Scene-based and routing-based auto-selection move the focus
  immediately; manual selection always wins and is never overridden
  silently.
- **Latency-sorted nodes.** Nodes are delay-tested in the background
  and sorted fastest-first, so the top of the list is the node you
  actually want.
- **Smart routing.** Local destinations go direct, everything else
  goes through the tunnel — rule sets instead of monolithic geo
  databases, so the tunnel extension stays light on memory.
- **Permission groups with per-node selection.** Accounts can belong
  to one or more permission groups, and within a group you pick
  exactly which nodes sync to your client.
- **Traffic statistics with a single source of truth.** Usage is
  counted on the client and synced to the panel, so the app, the web
  console and the admin view always agree — by day and by node.
- **Pay for what you use.** Traffic is billed by volume
  (¥0.35/GB), deducted from account balance. No bundles, no
  subscriptions, no annual-fee lock-in.

## Architecture

![BestHubs architecture](docs/architecture.svg)

```mermaid
flowchart LR
    subgraph Client["Client app"]
        UI["Flutter UI<br/>Home / Config / Data / Mine"]
        TUN["Tunnel extension"]
        CORE["Clash.Meta core<br/>rule sets · geo routing"]
        UI --> TUN --> CORE
    end
    PANEL["Panel service<br/>account · balance<br/>permission groups · node sync"]
    NODES["Node pool<br/>latency-tested, auto-sorted"]
    NET["Internet"]
    DIRECT["Direct<br/>local traffic bypass"]
    UI <-->|sync| PANEL
    CORE -->|tunnel| NODES --> NET
    CORE -->|smart routing| DIRECT
```

- `client/` — Flutter client (iOS / Android / macOS / Windows / Linux),
  derived from FlClash, GPL-3.0.
- `server/` — panel backend (account, permission groups, node
  management, billing), derived from Xboard, MIT.

## Tech stack

| Layer | Choice |
| --- | --- |
| Client UI | Flutter / Dart, Riverpod |
| Proxy core | Clash.Meta (rule-set based routing) |
| iOS tunnel | Network Extension (Packet Tunnel), thin extension layer |
| Panel | Laravel (PHP) + MySQL + Redis |
| Local data | Drift (SQLite) |

## Build from source

No prebuilt downloads are provided here. To build the client:

```bash
cd client
flutter pub get
flutter run          # debug build on a connected device
```

Platform release builds follow the standard Flutter toolchain for each
target (`flutter build apk` / `ios` / `macos` / `windows` / `linux`).
The panel in `server/` is a standard Laravel application
(`composer install`, configure `.env`, `php artisan migrate`).

## License

The client is licensed under **GPL-3.0** (see [`LICENSE`](LICENSE)).
The server component is **MIT**-licensed; its license notice is kept
with the server source. Upstream projects: FlClash (client) and
Xboard (panel) — thanks to both.
