# Local Operations
### A Star Citizen Community Project

**Public Alpha 0.7.1 · Free · Non-commercial · Unofficial**

Local Operations is being developed to help the Star Citizen community explore better companion tools for both traditional 2D and virtual reality gameplay. We are not doing this for financial gain. The purpose of this public project is to share our progress, encourage testing and discussion, gather ideas, and help everyone working towards complementary solutions.

[Download the latest public Alpha](https://github.com/BlackReach-Special-ops/Local-Operations-Public/releases/latest) · [Getting started guide](GETTING-STARTED.md) · [Release notes](RELEASE-NOTES.md) · [Report an issue or propose an idea](https://github.com/BlackReach-Special-ops/Local-Operations-Public/issues)

## Two complementary components

| Component | What it does |
|---|---|
| Hosted [Local Operations](https://local-operations.grok.me/) | Planning, role and deck layouts, fleet management, references, headset setup guidance and optional manual organisation coordination |
| Windows node | Official local CIG SDK telemetry, pilot deck, optional deliberate game actions on the gaming PC and paired read-only displays on a trusted LAN |

The Windows node works independently. No external relay or hosted account is required for personal telemetry. Phones, tablets and touchscreen laptops can access a paired local display. Live telemetry and game commands stay on the gaming PC or permitted local displays; they do not travel through the hosted website.

## Public Alpha scope

- Download the verified public package from **Releases**, not any older private/full-build download on the hosted site.
- Experimental external organisation communications are optional, start disabled and are not approved by CIG. Use manual coordination only; do not share telemetry or credentials.
- Native in-headset VR overlays, hardware-specific Stream Deck controls and physical device compatibility remain development/test goals rather than certified features.
- The public node excludes the private optional HOSAS derivative and camera skill while redistribution and compatibility are reviewed.
- The original development repository, its history and private builds remain private. This repository is for public distribution and collaboration around specifically released material.

## Quick start

1. Download the Windows ZIP and matching SHA-256 from [Releases](https://github.com/BlackReach-Special-ops/Local-Operations-Public/releases/latest), verify the hash, scan the file and extract it.
2. Install Node.js 22 LTS or newer from [nodejs.org](https://nodejs.org/) if needed.
3. Run `Install Local Operations.cmd` and choose **3**. Leave the console running.
4. Enable the game's telemetry with Local Services Access set to **Local Only**. Configure the passphrase at [the local setup page](http://127.0.0.1:3920/connect) on the gaming PC only.
5. Open [the local pilot deck](http://127.0.0.1:3920/deck). For phones/tablets, enable the paired read-only LAN display only on your trusted private network. Never expose port 3920 to the internet.

Read the full [Getting started guide](GETTING-STARTED.md) for hosted features, security, local/LAN setup, VR limits, troubleshooting and removal.

## Testing and participation

The public ZIP and checksum have been verified; all six automated node security/telemetry regression checks passed. Live-game, physical device, Windows installation and headset testing remain outstanding. This is an Alpha intended for discussion and further development, not a production-ready service.

Please raise reproducible bugs and suggestions in [Issues](https://github.com/BlackReach-Special-ops/Local-Operations-Public/issues). Include the game version (LIVE/PTU), platform, device, 2D/VR runtime and steps. Do not post game credentials, raw logs, private invitations or personal player data. For confidential concerns see [SECURITY.md](SECURITY.md).

## Licensing

This project is independent and is not endorsed by RSI or Cloud Imperium Games. Free, non-commercial use only. The CIG SDK licence and supplied third-party notices apply independently; authorised original material is covered by the [community licence](LICENSE). No paid features or advertising in this project. Public distribution of this specific package does not release the private development repository.

Made by the [Scrapyard Wars](https://scrapyardwars.com/) / BlackReach Special Ops community.
