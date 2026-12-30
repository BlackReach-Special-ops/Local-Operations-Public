# Local Operations
### A Star Citizen Community Project

**Public Development Alpha 0.8.0 · Free · Non-commercial · Unofficial**

Local Operations is a community development project for Star Citizen players in traditional 2D and VR. The aim is to explore ideas together, share practical implementations, encourage testing and help other developers produce better companion tools. There is no commercial intent. This is an evolving experiment, not a finished or certified product.

[Latest public release](https://github.com/BlackReach-Special-ops/Local-Operations-Public/releases/latest) · [Getting started](GETTING-STARTED.md) · [Relay setup](RELAY-SETUP.md) · [Release notes](RELEASE-NOTES.md) · [Contribute](CONTRIBUTING.md)

## What's new in 0.8.0

- **Adaptive local cockpit:** Flight, Landing, Navigation, Engineering, Combat, Mining, Salvage, Medical, On Foot/EVA and Performance. Automatic role/mode selection with manual override, large text, full-screen support and clearly labelled simulated preview.
- **Local game actions:** searchable catalogue of game-advertised momentary actions and saved keys. Each deliberate press requests one documented action; no automatic actions, macros or key injection.
- **Local devices:** individual one-time PIN pairing, local QR address, selected private network/subnet, revocable device access. Phones, tablets and other browser displays are read-only.
- **Service management:** optional desktop shortcut, service-health indicators, diagnostic report, private-network Windows firewall setup, configurable HTTP port, reader restart and controlled shutdown/restart.
- **Personal references:** opt-in bounded local session journal, manually entered waypoint notes, approximate surface bearing/distance calculator and deliberately requested UEX community commodity averages.
- **Stream Deck:** included native plugin with configurable instruments, game commands, page shortcuts and lock control. Uses a separate authenticated loopback-only bridge; requires Stream Deck 7.1+.
- **VR alert feed:** experimental local JSON feed compatible with our separate [BlackReach Wingman VR Alert Overlay](https://github.com/BlackReach-Special-ops/Wingman-VR-Alert-Overlay). The current renderer supports Direct3D bindings, not Vulkan; native in-headset Star Citizen display is not verified.

## Downloads

- [Windows node and Stream Deck plugin](https://github.com/BlackReach-Special-ops/Local-Operations-Public/releases/download/v0.8.0/Local-Operations-0.8.0-PUBLIC-ALPHA.zip) · [SHA-256](https://github.com/BlackReach-Special-ops/Local-Operations-Public/releases/download/v0.8.0/Local-Operations-0.8.0-PUBLIC-ALPHA.zip.sha256)
- [Authorised public development source and tests](https://github.com/BlackReach-Special-ops/Local-Operations-Public/releases/download/v0.8.0/Local-Operations-0.8.0-PUBLIC-ALPHA-SOURCE.zip) · [SHA-256](https://github.com/BlackReach-Special-ops/Local-Operations-Public/releases/download/v0.8.0/Local-Operations-0.8.0-PUBLIC-ALPHA-SOURCE.zip.sha256)
- [Optional compatible 0.7.2 relay](https://github.com/BlackReach-Special-ops/Local-Operations-Public/releases/download/v0.8.0/Local-Operations-Relay-0.7.2-PUBLIC-ALPHA.zip) · [SHA-256](https://github.com/BlackReach-Special-ops/Local-Operations-Public/releases/download/v0.8.0/Local-Operations-Relay-0.7.2-PUBLIC-ALPHA.zip.sha256)

The Windows node and optional relay can be used independently. The existing [hosted planning application](https://local-operations.grok.me/) is separate and has not been upgraded by this release. Use the GitHub download, not older hosted packages.

## Quick start

1. Verify the archive hash, run your malware scan, and extract into a fresh folder. Keep your old build until testing is complete. Install [Node.js 22 LTS or newer](https://nodejs.org/) if necessary.
2. Stop any earlier node, run **Install Local Operations.cmd**, choose **1** for a desktop shortcut and **3** to start. The cockpit opens on the host PC (default http://127.0.0.1:3920/deck). Preview demo requires no running game.
3. Open Settings. Enable Game Telemetry in Star Citizen, leave Local Services Access on **Local Only** and enter the passphrase on the host if not detected. Enable Game Telemetry Actions and local control permissions only if wanted.
4. Optional: enable LAN on a trusted private network, scan the displayed QR or open the host address and enter its one-time PIN. The display is read-only. Do not publicly expose the node.
5. For Stream Deck, install the included plugin, enable Native Stream Deck in host Settings, and configure keys. The VR feed requires the separate supported renderer; disable the other feed publisher first.

## Experimental communications

The existing optional independent relay is retained unchanged and remains compatible with 0.8.0. **OFF by default; OFF recommended. Development and discussion only, not approved for live SDK telemetry sharing.** It accepts only explicit manual role, readiness and intent reports and fixed synthetic exercises. Individual tokens are revocable, reports expire after 15 minutes and HTTPS protects transport, not end-to-end data.

Why actual telemetry sharing is disabled: sections 4–5 of the [CIG developer terms](https://github.com/cig-oss/starcitizen-sdk/blob/main/LICENSE) require player control over actions and restrict processing and transfers of player telemetry. We have not established permission for pooling or sharing live SDK telemetry across players. The device-local SDK connection, LAN displays and native device bridge never export live SDK frames to the relay or hosted app. An experimental toggle does not grant permission to do so. We welcome clarification and community discussion about future secure fleet coordination.

## Testing and limitations

**26 automated tests passed** on Linux including a real local synthetic gRPC server, action gating, LAN pairing/revocation, native bridge, journal/VR feed, service restart/port settings, relay protocol and real HTTPS. The Elgato plugin validated and packed successfully; ZIP integrity, checksums, extracted node startup and SDK schema hashes passed.

This is not a finished or security-certified product. Windows installation/firewall, live game, physical touch devices, physical Stream Deck, native VR rendering, live UEX responses and visual responsive browser tests remain unverified. The browser executable was unavailable. No completed independent antivirus test is claimed. SDK lacks detailed mining/salvage readings and position data; native Vulkan overlay, full planetary daylight/map functionality, raw log history and a Windows tray service are development targets.

## Contribute

Share ideas, reproducible bugs and implementations through [Issues](https://github.com/BlackReach-Special-ops/Local-Operations-Public/issues) or pull requests. The release contains the authorised node, original Stream Deck source and compatible relay tests so others can experiment. See [contribution guidance](CONTRIBUTING.md). We do not publish the private full hosted application, historical development builds or deployment credentials. Please never post secrets, account information, player identifiers or raw game logs.

Independent and not endorsed or supported by RSI/CIG. Free and non-commercial. Original explicitly released project material is covered by the [Community Licence](LICENSE); official SDK materials and third-party components have their own notices and terms. The project is source-available, not an OSI-approved open-source licence. Made by [Scrapyard Wars](https://scrapyardwars.com/) / BlackReach Special Ops.
