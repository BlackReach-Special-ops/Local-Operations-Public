# Local Operations
### A Star Citizen Community Project

**Public Alpha 0.7.2 · Free · Non-commercial · Unofficial**

Local Operations is being developed to help the Star Citizen community explore better companion tools for both traditional 2D and virtual reality gameplay. We are not doing this for financial gain. The purpose of this public project is to share progress, encourage testing and discussion, gather ideas, and help everyone working towards complementary solutions.

[Latest public release](https://github.com/BlackReach-Special-ops/Local-Operations-Public/releases/latest) · [Getting started](GETTING-STARTED.md) · [Relay setup](RELAY-SETUP.md) · [Release notes](RELEASE-NOTES.md) · [Issues and development discussion](https://github.com/BlackReach-Special-ops/Local-Operations-Public/issues)

## What's new in 0.7.2

**Experimental node communications are back**, with a separate deployable test relay and dedicated configuration page. It is **OFF by default and OFF is recommended**. Before enabling, acknowledge the development-only warning.

- Private, authenticated group board using an optional self-hosted HTTPS relay.
- Deliberately selected manual role, readiness and intent reports.
- Fixed simulated telemetry exercises, prominently marked **SIMULATED · NOT GAME DATA**.
- Separate revocable member tokens, 15-minute report expiry and a clear disable control.
- Live CIG SDK data remains on the gaming PC and permitted local displays. There is no automatic SDK upload, credential sharing or remote game control.

This project welcomes discussion and development of future fleet collaboration ideas. The experimental protocol is not approved for live SDK telemetry sharing and must not be used for that purpose.

**Why live sharing is disabled:** Sections 4–5 of the [CIG SDK developer terms](https://github.com/cig-oss/starcitizen-sdk/blob/main/LICENSE) limit telemetry to the player's device and connected local peripherals unless a specific transfer is expressly permitted; they also restrict pooling telemetry across players. We have not established permission for live remote SDK sharing, and CIG has not approved this integration. The public Alpha intentionally retains the experimental communications architecture for community discussion, manual coordination and synthetic test data rather than enabling live telemetry transfer. A user acknowledgement does not enable live SDK sharing. We welcome clarification and development proposals.

<details>
<summary>Actual experimental panel test screenshot (tablet viewport, synthetic test data)</summary>

![Experimental node connection, manual report and simulated group board](docs/images/experimental-072.png)

</details>

## Components

| Component | What it does |
|---|---|
| Windows node | Live personal CIG SDK pilot deck, optional local game actions, paired read-only LAN displays, and optional experimental relay panel |
| Optional Linux/Proxmox relay | Private experimental group board for manual and synthetic reports, independent member tokens, HTTPS reverse proxy setup |
| Existing [hosted Local Operations](https://local-operations.grok.me/) | Separate planning, role/deck layouts, fleet and reference tools, VR setup guidance; the current hosted deployment is not required for the public node |

Personal telemetry needs no website, relay or hosted account. The separate relay sees the explicitly chosen reports; HTTPS encrypts transport, not end-to-end data. It is a test device, not production organisation hosting.

## Downloads

- [Windows public Alpha ZIP and SHA-256](https://github.com/BlackReach-Special-ops/Local-Operations-Public/releases/latest)
- [Separate relay ZIP and SHA-256](https://github.com/BlackReach-Special-ops/Local-Operations-Public/releases/latest)

Use the public GitHub release, not older downloads on the hosted website.

## Quick start

1. Download the Windows ZIP and matching checksum, verify the hash, scan and extract into a new folder. Install Node.js 22 LTS or newer from [nodejs.org](https://nodejs.org/) if needed. Stop a previous node first.
2. Run `Install Local Operations.cmd` and choose **3**. Keep the console open.
3. Enable the game's telemetry with Local Services Access set to **Local Only**. Configure it at [local PC setup](http://127.0.0.1:3920/connect) on the gaming PC only.
4. Open [the local pilot deck](http://127.0.0.1:3920/deck). Pair a read-only phone/tablet on your trusted home LAN if desired; never forward TCP 3920.
5. To experiment with the relay, provision your own private test group using the [relay setup guide](RELAY-SETUP.md), then open [Experimental communications](http://127.0.0.1:3920/experimental). Accept the warning, enter the HTTPS origin and individual member token and explicitly enable. Use only the available manual choices or fixed mock scenarios. No automatic reports are sent.

The feature is off on every restart. Disable cancels in-flight requests and clears local state; previously delivered reports expire after 15 minutes, or can be withdrawn beforehand.

## Testing and participation

Both archives passed SHA-256 and ZIP integrity checks. All 17 Linux package tests passed, including real TLS, two-member communication and the local node routes. Twelve Windows extracted-node regression tests and the Windows HTTP smoke check passed. The experimental setup page was tested at phone, tablet and desktop widths. Real Star Citizen gameplay, physical VR/headsets/devices, actual Proxmox deployment and production acceptance remain outstanding.

Native VR overlay, hardware-specific Stream Deck integrations and the optional private HOSAS and camera tools remain separate development/review targets. The full private repository and historical builds stay private. This is a public distribution and discussion repository, not a release of the private server source.

Please raise reproducible bugs and suggestions in [Issues](https://github.com/BlackReach-Special-ops/Local-Operations-Public/issues). Include the game version (LIVE/PTU), platform, device, 2D/VR runtime and steps. Do not post credentials, raw logs, private invitations or player data. For confidential concerns see [SECURITY.md](SECURITY.md).

## Licensing

Independent and not endorsed by RSI or Cloud Imperium Games. Free, non-commercial use only. CIG SDK material and supplied third-party notices apply independently; authorised original material is covered by our [community licence](LICENSE). No paid features or advertising in this project.

Made by the [Scrapyard Wars](https://scrapyardwars.com/) / BlackReach Special Ops community.
