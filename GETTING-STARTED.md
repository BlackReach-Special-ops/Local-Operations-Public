# Local Operations 0.7.2 — Public Alpha
### A Star Citizen community project by Scrapyard Wars / BlackReach Special Ops

**Free, non-commercial, experimental and independent.** Our purpose is to help everyone developing better Star Citizen companion tools for flat-screen (2D) and virtual reality (VR) play. We welcome discussion, testing, feedback, interoperability proposals and independent development. There are no fees, paid features, advertising, sponsorship or donation incentives in this project. It is not endorsed or supported by RSI or Cloud Imperium Games (CIG).

This is an invitation to community testing, not a production-ready product. Public release downloads and public discussion are separate from our private development builds. Only specifically authorised release material is made available.

## Two parts — use either or both

| Component | Function | Where it runs |
| --- | --- | --- |
| Hosted website | Operations pages; role/deck layouts; fleet records, planning, reference tools, VR setup guidance and optional manual organisation coordination | Browser, including phones, tablets and computers |
| Windows node | Live personal SDK telemetry, optional deliberate local commands, and optional paired read-only local displays | On the same Windows gaming PC as Star Citizen |

The node **does not require the hosted website or an external relay** for personal telemetry. Version 0.7.2 adds a separate optional experimental relay connection for manual coordination and fixed simulated exercise reports. The hosted site is not a live telemetry transport. No SDK frames, session passphrases, or game commands are sent to it.

## 1. Hosted application

Visit [Local Operations](https://local-operations.grok.me/) (existing hosting address; the planned migration is to localops.scrapyardwars.com. Deployment of the revised website guide and download links is not yet verified; use GitHub for this release). Use **Ops**, **Decks**, **Fleet**, **Plan**, **Command**, **VR**, and the other relevant tabs for layouts, planning, reference tools and headset setup. Without the Windows node, the site is still useful for planning. Site readings must not be treated as live SDK data; use the local deck for that.

External organisation communications start OFF on each browser load. They are **experimental, not approved by CIG**, and intended for explicit, manually entered coordination only. Never enter or upload CIG telemetry, passphrases, account credentials, or raw game logs; do not forward the node's port to the internet. The current board implementation uses private invitations, separate member and commander credentials and revocation. It has no complete account identity, passkey or membership recovery system. Use only trusted test groups, never sensitive or production fleet records. Legacy six-character boards must be recreated. Do not remove the independent host's tester-access gate merely to open public downloads; production organisation hosting requires further review. The public download and discussion project does not include the private server source or deployment secrets.

## 2. Install the Windows node

1. Download the public Alpha Windows ZIP and its SHA-256 file from the [latest public release](https://github.com/BlackReach-Special-ops/Local-Operations-Public/releases/latest). Use this repository's verified package, not an older full-build download on the hosted website. Use the matching filename and scan the ZIP with an up-to-date security product before extracting.
2. In PowerShell, verify the downloaded file using:
   ```powershell
   Get-FileHash .\Local-Operations-0.7.2-PUBLIC-ALPHA.zip -Algorithm SHA256
   ```
   Compare the digest with the published checksum. A matching checksum confirms file integrity, not malware safety.
3. Install Node.js 22 LTS (64-bit) from [nodejs.org](https://nodejs.org/) if not already present. The public node package expects a locally installed supported Node.js runtime. Extract to a normal local folder, not inside the Star Citizen installation or an existing private-build folder.
4. Stop any earlier node (Ctrl+C in its console). Run **Install Local Operations.cmd** and choose **3 – Start the local pilot deck**. Leave the console running. Pinned npm dependencies are included; missing dependencies can be installed by the supplied start script.
5. On the gaming PC, open [local node setup](http://127.0.0.1:3920/connect).
6. In Star Citizen, enable Game Telemetry under the relevant game Options (Comms / FOIP / VR / Head Tracking); keep Local Services Access on **Local Only**. If a local telemetry passphrase is not detected automatically, copy it from the game into the local setup page, never into the hosted website. The node holds this value in process memory.
7. Open [the local pilot deck](http://127.0.0.1:3920/deck) on the gaming PC. The reader connects to the official local game endpoint at 127.0.0.1:2942. It should show live values only while the game provides them; if disconnected, stale readings are cleared. No relay required.
8. Optional momentary controls start OFF. Enable Game Telemetry Actions in the game and explicitly enable local controls in the node setup only if you want them. Each action must be deliberately initiated. Hosted and LAN clients cannot issue these commands.

### Phone, tablet, touchscreen or secondary display

On your gaming PC, enable **LAN display** in the local setup. Use a trusted private home network only. The setup shows the PC's LAN address and pairing key. Open the displayed address on a phone/tablet connected to the same network and enter the key. This is read-only. It uses HTTP, not encrypted HTTPS; do not use public Wi-Fi, shared networks or internet port forwarding. Keep the firewall enabled, do not allow public-network access, and do not open port 3920 to the internet. Disable LAN access when finished. Restarting the node clears LAN/action permissions and rotates the display key. A touchscreen directly attached to the PC can use the local deck without LAN access.

### VR and 2D

Use the same local node and telemetry deck in 2D, or on a secondary monitor while playing in VR. The hosted VR page contains headset/runtime checks and experimental browser VR functionality; it does not establish that a native in-headset Star Citizen overlay works while the game owns the headset. Native OpenXR/Pimax/Quest compatibility and physical headset testing are outstanding. Do not launch an immersive browser VR session while the game is using the runtime. Stream Deck, previous private-build XR helpers, Ghost HOSAS profiles and Star Director are not part of this public node-only Alpha package; their public redistribution and/or hardware and compatibility verification require separate reviews. We welcome work towards those integrations.

### Stop or remove

Close the node console (Ctrl+C) to stop its listener. Closing the browser alone does not stop the node. To remove the public node, stop it and delete only the extracted public-node folder. It does not uninstall Star Citizen, your Node.js runtime, HOSAS, Wingman or third-party tools. Disable optional game telemetry/actions in the game if no longer wanted.

### Troubleshooting

- Node won't start: check that Node.js and npm work in a new terminal, that TCP 3920 is not occupied by an old node, and that the ZIP is fully extracted.
- No readings: confirm the game is running, telemetry is enabled, the passphrase is correct, and Local Services Access is Local Only. Use the local deck, not the hosted Live page.
- LAN display not reachable: confirm it is explicitly enabled, on the same trusted private network, paired, and not blocked by a legitimate private-network firewall rule. Never disable the firewall or expose the port to the internet.
- No game actions: see game telemetry action settings and the local controls switch; test carefully, one deliberate action at a time.

## 3. Experimental node communications (optional)

**OFF is recommended. Development and discussion only. Not approved by CIG for live SDK telemetry sharing. Do not use with real player telemetry.**

**Why live sharing is disabled:** Sections 4–5 of the [CIG SDK developer terms](https://github.com/cig-oss/starcitizen-sdk/blob/main/LICENSE) limit telemetry to the player's device and connected local peripherals unless a specific transfer is expressly permitted; they also restrict pooling telemetry across players. We have not established permission for live remote SDK sharing, and CIG has not approved this integration. The public Alpha intentionally retains the experimental communications architecture for community discussion, manual coordination and synthetic test data rather than enabling live telemetry transfer. A user acknowledgement does not enable live SDK sharing. We welcome clarification and development proposals.

This new node feature is separate from hosted organisation communications. It does not alter local pilot telemetry. It uses authenticated HTTPS to a separately deployed private test relay, not the hosted website. No relay is needed for the other node functions.

1. Download the separate **Local-Operations-Relay-0.7.2-PUBLIC-ALPHA.zip** and checksum from [Releases](https://github.com/BlackReach-Special-ops/Local-Operations-Public/releases/latest). A group administrator can deploy it on Linux/Proxmox using its own included guide; a trusted HTTPS origin and per-member relay token are required. The relay backend binds to loopback only. Do not expose the gaming node or backend ports to the internet.
2. On each Windows gaming PC, start the public node. Open [experimental communications](http://127.0.0.1:3920/experimental) from the PC setup page.
3. Read the warning, enter the HTTPS relay origin and your individual member token (not the game's passphrase), acknowledge and enable. Enabling sends nothing and the setting and credentials are kept only in process memory. Every node restart starts OFF.
4. Select a manual role/readiness/intent report or a built-in synthetic exercise, and press Send. Refresh the private group's latest reports. Every simulated report is prominently labelled **SIMULATED · NOT GAME DATA**. Neither the node nor the relay accepts live SDK fields, arbitrary telemetry values, raw logs, text, or remote game commands.
5. Withdraw your report if desired, then disable. Disabling cancels active requests, discards local relay credentials and clears the local board. Previously delivered reports otherwise expire in 15 minutes. The group administrator can revoke individual member tokens.

The relay operator can see the submitted reports; transport is HTTPS, not end-to-end encryption. One relay instance hosts one private group, with no report database. Real Linux/Proxmox deployment and certificate issuance remain outstanding. See [relay setup](RELAY-SETUP.md) and the included relay README for the service and TLS deployment examples. The public test does not restore real SDK telemetry pooling; it restores the development architecture for permitted and synthetic data only.

## Feedback and testing

Please use public GitHub Issues for reproducible, non-sensitive bugs and suggestions; discussions are welcome. Include Windows version, game LIVE/PTU build, 2D/VR/headset/runtime, screen size, device, exact version and steps. Redact player names, organisation invitations, credentials, screenshots with personal details, raw logs and private IP addresses. Report security and privacy concerns privately, not in Issues; use the existing published [Scrapyard Wars privacy contact](https://scrapyardwars.com/privacy-policy/) for a confidential initial contact, and do not send secrets or raw player telemetry.

The original 0.7.1 private candidate passed automated Windows/local HTTP, TypeScript, PostgreSQL authorisation/migration, package, Docker and Caddy checks; seventeen inherited template test failures existed unchanged in the baseline. This public 0.7.2 node preserves the reduced public 0.7.1 package and adds the experimental relay. All 17 Linux package tests and 12 Windows node regression tests passed, including an extracted Windows-node HTTP smoke test. The local experimental page was also tested at 390, 768 and 1280 pixel widths. Checks verify the original security gates plus strict manual/synthetic protocol, default-off, member revocation, expiry, HTTPS certificate validation and actual two-client exchanges. Live-game, physical headset, tablet, Windows install and independent-host TLS/backup restore are still outstanding. No unsupported VR or hardware claim is made.

## Data and licensing

The local reader uses telemetry for the player's own displays. It does not send telemetry to the hosted site or experimental relay, pool real game telemetry, collect RSI account passwords, or intercept game communications. The separately gated relay handles only choices made by the user from a restricted manual status list and fixed synthetic exercise presets. Relay member tokens are separate from game credentials; token hashes are stored on the relay, while reports are in memory for up to 15 minutes. LAN telemetry is opt-in, on the trusted network, and unencrypted. Hosted planning settings can be stored in the browser; organisation membership/session credentials and manually submitted coordination content may be stored by the hosted service (membership credentials are hashed server-side). Manual organisation data retention and deletion operations remain experimental; avoid sensitive data and request deletion through the private contact above. The hosted operator’s access logs and provider retention are distinct from the local node; this Alpha does not establish a production privacy service.

Keep all supplied licence and notice files. The official SDK is governed by the [RSI developer terms](https://github.com/cig-oss/starcitizen-sdk/blob/main/LICENSE); SDK materials remain under those terms, not our own licence. Star Citizen trademarks and intellectual property belong to their respective owners. Original project material in the authorised public package is available for non-commercial community experimentation subject to the included licence; private repository material is not released. This is not a claim that the project uses an OSI-approved open-source licence. Do not automate gameplay or use undocumented game interfaces. Respect third-party rights and all applicable CIG rules.

