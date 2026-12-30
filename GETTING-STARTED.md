# Local Operations 0.8.0 — Community testing guide

Free, unofficial and experimental. Use the [latest public release](https://github.com/BlackReach-Special-ops/Local-Operations-Public/releases/latest). Read its included README.txt and TEST-REPORT.txt. This is not a production or safety-certified tool.

## Windows node

1. Obtain the Windows ZIP and SHA-256 file. Check using PowerShell: `Get-FileHash .\Local-Operations-0.8.0-PUBLIC-ALPHA.zip -Algorithm SHA256`. Compare with the published digest and scan the ZIP. Extract to a fresh folder outside the Star Citizen installation.
2. Install Node.js 22 LTS or newer from [nodejs.org](https://nodejs.org/). Stop older nodes. Run `Install Local Operations.cmd`: choose 1 to create a desktop shortcut, 3 to start. The launcher opens the cockpit at http://127.0.0.1:3920/deck (or the configured port).
3. Preview demo is simulated; it cannot execute commands. Open Settings; enable Game Telemetry in the game's Options > Comms, FOIP, VR & Head Tracking. Keep Local Services Access on **Local Only**. The official SDK reader uses 127.0.0.1:2942. Enter the passphrase in host Settings if automatic detection fails. Never enter it on the hosted website or another device.
4. Select Auto role or choose a manual Flight, Landing, Navigation, Engineering, Combat, Mining, Salvage, Medical, On Foot/EVA or Performance view. No SDK readings are invented. Debug Info is optional for performance readings; these are not headset FPS.
5. Game commands require separate explicit host-local control enablement and Game Telemetry Actions in the game. One deliberate press is one documented momentary action. No macros, automation or held actions.
6. Stop via Settings > Exit & stop services, or close the launcher with Ctrl+C. Restart Reader, Restart Node, changing the HTTP port and a private firewall setup are available in Settings. The Windows scripts require actual Windows testing; respect security policies.

## Phone, tablet or touchscreen

A display attached to the host PC can use the local browser directly. For a second device on the same trusted private home network, select the host's private IPv4 interface in Settings and enable LAN. Scan the QR or open its address; enter the six-digit pairing PIN shown on the host within two minutes. Each PIN pairs one device and is consumed; create a new PIN per device. Access is read-only and can be revoked individually. Use only your own trusted network: HTTP is not encrypted. Do not enable CIG external access, public Wi-Fi access, or router port forwarding. Disabling LAN or restarting revokes pairing.

If blocked by Windows firewall, open the Settings firewall tool or run Firewall Setup.cmd. It asks for administrator approval and explicit confirmation before creating a named rule restricted to Node.js, the chosen port, Private profile and LocalSubnet. Re-run after a port change; remove it when no longer needed. Do not disable the firewall or lower Windows execution policy.

## Native Stream Deck

Install Stream Deck 7.1+ and double-click the plugin in the archive's StreamDeck folder. In host Settings enable Native Stream Deck. Drag Live instrument, Game command, Local Operations shortcut or Lock actions onto supported buttons or encoders and use the property inspector to configure each. Game controls must be enabled separately and supported by the current game seat. Lock disables host game commands. A per-session loopback bearer token is unrelated to the game passphrase. Physical devices still require testing.

## VR

Use the local deck on the PC or a second display while in VR. Optional VR Feed produces the documented local JSON format for the separate [Wingman VR Alert Overlay](https://github.com/BlackReach-Special-ops/Wingman-VR-Alert-Overlay). Stop the Wingman alert publishing skill before enabling this feed to avoid two writers. The renderer currently supports Direct3D bindings, not Vulkan. This release does not install an OpenXR layer or alter your runtime. Actual Pimax, Quest, VectorXR and headset rendering need separate verification.

## Local journal and references

The personal journal is opt-in; it records a maximum of 100 minimal local session summaries and can be deleted. It stores times, last vehicle, roles and event counts, not raw logs or player identities. Settings are stored in `%LOCALAPPDATA%\BlackReach\LocalOperations`. Reference provides manual waypoint notes saved in the host browser and a manual approximate spherical bearing/distance calculator, not live positional navigation. UEX reference is explicitly fetched from the documented [UEX public commodities endpoint](https://uexcorp.space/api/documentation/id/get_commodities/) and cached for one hour. No player telemetry, selected quantity, location or search is sent; prices are community averages.

## Hosted application and relay

The separate [hosted planning application](https://local-operations.grok.me/) is not required for personal telemetry; it has not been updated with this node release. Its account, board and hosting limitations remain experimental; do not remove its independent tester access gate or use sensitive production organisation records. The optional existing 0.7.2 relay is compatible with 0.8.0. Use [RELAY-SETUP.md](RELAY-SETUP.md) to deploy independently on Linux/Proxmox. The node's experimental connection is **OFF by default and OFF recommended**, with explicit warning acknowledgement. Use only the predefined manual coordination choices and fixed synthetic exercises. No live SDK sharing, raw logs, credentials or remote game commands. The hosted site is not a live SDK data transport.

## Help and testing

Report non-sensitive reproducible bugs in [Issues](https://github.com/BlackReach-Special-ops/Local-Operations-Public/issues), with game version, Windows version, runtime, 2D/VR, exact hardware, node version and steps. Redact player identity, passwords, tokens, private IPs and logs. See [SECURITY.md](SECURITY.md) for security concerns. See release notes for verified tests and outstanding tests. No production or independent AV acceptance is claimed.

Official [CIG SDK terms](https://github.com/cig-oss/starcitizen-sdk/blob/main/LICENSE) apply. We keep original authorised public node material free and non-commercial; private full source and deployment secrets remain private. This is source-available community material, not OSI-approved open source.
