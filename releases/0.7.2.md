# Local Operations 0.7.2 — Experimental Communications Alpha

**Public community test release · Free, non-commercial, unofficial.**

Our goal is to help develop better companion tools for Star Citizen's 2D and VR players. This release restores the remote communications architecture as a visible, optional development and discussion feature, while preserving personal local telemetry independently of the network.

## What's new

- A dedicated **Experimental communications** page in the Windows node, linked from PC setup. Default and recommended state: **OFF**. Explicit acknowledgement is necessary to enable.
- Separate optional relay for a private group on a Linux server, VM or Proxmox container. The relay uses individual revocable member tokens, authenticated HTTPS transport via your own Caddy reverse proxy and latest reports that expire after 15 minutes.
- Explicit manual role, readiness and intent reports and fixed, clearly labelled simulated telemetry scenarios. Other authenticated members can refresh their shared test board.
- No automatic game-data upload, no forwarding of the local SDK passphrase, no remote game commands. Live SDK fields, arbitrary measurements, free text and unexpected payloads are rejected at both ends. An enable toggle is not permission to share actual SDK telemetry.
- Turning off cancels ongoing requests and clears local state; the feature starts OFF on every restart.

## Downloads

- **Local-Operations-0.7.2-PUBLIC-ALPHA.zip** — Windows node and setup instructions. Requires Node.js 22 LTS or newer.
- **Local-Operations-Relay-0.7.2-PUBLIC-ALPHA.zip** — separately deployable Linux relay and Caddy/service examples. Optional.
- Each archive has a matching SHA-256 checksum. Extract into new folders; stop previous nodes before upgrading.

## Getting started

Run the Windows menu and choose 3. Open http://127.0.0.1:3920/connect; use the local deck for live personal telemetry, or open the **Experimental communications** section. Use the setup guide included with the relay to create your own private test group. No relay is necessary for the local PC deck or paired read-only LAN displays.

## Verification and limitations

The original 0.7.1 public node was preserved as the base package. Automated checks cover its six original telemetry/security regressions, default-off and explicit acknowledgement, strict source/field validation, membership and expiry, authenticated two-client exchanges, actual TLS trust/redirect refusal and local HTTP route integration. All 17 Linux package tests and 12 Windows node regression tests passed; the extracted Windows-node smoke test passed, and a local browser smoke test passed at 390, 768 and 1280 pixel widths. Actual live gameplay, physical VR/Windows/mobile hardware, deployment on a real Proxmox server, certificate issuance and independent production security acceptance remain outstanding. The relay sees the selected reports; transport is HTTPS, not end-to-end encryption. It has no full account identity or production organisation database.

Only explicitly authorised public material is included. The private full build, Ghost HOSAS derivative and unreleased camera/VR/Stream Deck integrations remain private or pending review. The development repository is not being opened. The separate hosted Grok site is not used by this node relay, nor is a public hosted site migration part of this build.

**Experimental feature: OFF is recommended.** Development and discussion only; not approved by CIG for live SDK telemetry sharing. Do not use it to share real player telemetry. Applicable CIG SDK terms continue to apply. Feedback, testing and contributions are welcome.

## SHA-256 verification

- `Local-Operations-0.7.2-PUBLIC-ALPHA.zip`: `71ebbc4cbeefdc5eefdc5306670b43ceb32a045f6cecaec5df09929ded8bfe91`
- `Local-Operations-Relay-0.7.2-PUBLIC-ALPHA.zip`: `406b0a6d98d0d2fa5b138b471252683c868c0275d8c8ac3d29a4e35884f4a5f7`

Read the [getting-started guide](https://github.com/BlackReach-Special-ops/Local-Operations-Public/blob/main/GETTING-STARTED.md) and [relay setup guide](https://github.com/BlackReach-Special-ops/Local-Operations-Public/blob/main/RELAY-SETUP.md).
