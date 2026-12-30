# Local Operations 0.8.0 — Adaptive Cockpit & Local Device Development Alpha

**Public community development release — free, non-commercial, independent.**

The objective is to share ideas and practical improvements with the Star Citizen community and encourage testing, discussion and collaborative development for both 2D and VR. This is an experimental release, not a finished or commercial product.

### Changes

- Ten role-based local cockpit views, automatic seat/operator mode selection and manual override, responsive layouts, full screen and adjustable text.
- Expanded official SDK projection: vertical speed, landing gear, power, annunciators, weapon readiness, personal vitals, quantum alignment, game performance and other supported fields. Missing fields remain unknown.
- Dynamic game-advertised action catalogue, searchable categories, saved keys and deliberately triggered supported momentary commands. Local controls OFF by default.
- Network selection; locally generated QR address, expiring single-use six-digit PIN, per-device bearer sessions, local-subnet restriction, revocation and read-only LAN.
- Settings/service status, opt-in desktop shortcut, private Windows firewall tool, port configuration, reader restart, shutdown and restart. Local mode works independently without a relay.
- Native Stream Deck plugin (Windows Stream Deck 7.1+, button/encoder actions, bridge off by default): instruments, configurable commands, shortcuts and lock. Original BlackReach plugin UUID retained.
- Opt-in local JSON alert feed for the existing separate BlackReach Wingman VR Alert Overlay. The renderer currently does not support Vulkan. No native headset result claimed.
- Opt-in bounded personal journal; manual waypoints and spherical bearing/distance calculator; optional UEX commodity averages reference. No telemetry upload to UEX.
- Existing manual/fixed-synthetic relay protocol and separately deployable **0.7.2 relay** preserved; no update required for existing relay users.
- Authorised public node, plugin and relay source/test snapshot provided for community study and contribution. Private full hosted application and historical private builds remain private.

### Downloads

The Windows node and source snapshot have matching SHA-256 files. The compatible 0.7.2 relay is included separately for convenience.

- Local-Operations-0.8.0-PUBLIC-ALPHA.zip
- Local-Operations-0.8.0-PUBLIC-ALPHA-SOURCE.zip
- Local-Operations-Relay-0.7.2-PUBLIC-ALPHA.zip

Verify hashes and scan independently; extract into new directories, not older installs. Node.js 22 LTS or later required. Run Install Local Operations.cmd. See [getting started](https://github.com/BlackReach-Special-ops/Local-Operations-Public/blob/main/GETTING-STARTED.md).

### Verification

26 automated tests passed on Linux with a real synthetic gRPC SDK service (21 node and 5 compatible relay), including access restrictions, 199 valid momentary actions from 200 synthetic advertised actions, negative command responses, pairing/revocation, device bridge, session journal, VR feed, custom-port restart/shutdown and HTTPS relay exchanges. The plugin passed Elgato manifest validation and packaging. Runtime JS and official SDK schema hashes verified; clean extracted test archive started. Public packages have the same tested runtime source; public distribution notices were updated. ZIPs and checksums verified.

**Outstanding:** real Windows installer/firewall configuration, malware/AV and current dependency vulnerability scan, live Star Citizen, physical Stream Deck, phone/tablet/touch devices, real UEX response, visual responsive browser testing (Chromium executable unavailable), native OpenXR renderer and hardware. Native Vulkan VR is not supported by the current renderer. Full map/daylight, automatic coordinate capture, detailed mining/salvage data, raw Game.log history and tray service are not included. This build is explicitly being published for further testing and contribution before final acceptance.

### Experimental communications and data

Default OFF and OFF recommended. Only deliberate fixed manual and synthetic reports can be sent to a separate authorised HTTPS relay; no automatic SDK transfer, live player telemetry pooling, credential sharing or remote game actions. Experimental architecture is for discussion and development; not CIG-approved for live telemetry sharing. The [CIG developer terms](https://github.com/cig-oss/starcitizen-sdk/blob/main/LICENSE) apply independently. No hosted deployment or change to private application has been made.

We welcome independent ideas, contributions and tests. We are not seeking commercial gain. Please respect the [community licence](https://github.com/BlackReach-Special-ops/Local-Operations-Public/blob/main/LICENSE), official SDK terms and other authors' rights. CommandGlass was used only as a functional reference; no code, branding or artwork from it has been reused.

[Contribute](https://github.com/BlackReach-Special-ops/Local-Operations-Public/blob/main/CONTRIBUTING.md) · [Report bugs](https://github.com/BlackReach-Special-ops/Local-Operations-Public/issues)

### SHA-256

- `Local-Operations-0.8.0-PUBLIC-ALPHA-SOURCE.zip`: `2d1532f4cf16b46e146f336ba9edf86aa1abd4ec2a77626b2226c225a0a7fb05`
- `Local-Operations-0.8.0-PUBLIC-ALPHA.zip`: `e8b4aec93bc55a19bdcae1c0ee9bb5ce4622d4ca58e91ee6db50781d7cec6082`
- `Local-Operations-Relay-0.7.2-PUBLIC-ALPHA.zip`: `406b0a6d98d0d2fa5b138b471252683c868c0275d8c8ac3d29a4e35884f4a5f7`
