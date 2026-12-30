# Security and privacy

Do not publish security-sensitive information or credentials in Issues. For confidential initial contact, use the published [Scrapyard Wars privacy contact](https://scrapyardwars.com/privacy-policy/) without sending secrets or raw player telemetry. Include the build version, reproducible non-sensitive description and affected component.

Use the official SDK locally and keep Local Services Access on Local Only. Do not expose the local HTTP port (default TCP 3920) to the internet or public Wi-Fi. LAN is trusted-private-subnet only, unencrypted HTTP, default OFF, read-only, with expiring one-time PINs, individual revocable tokens and no remote game commands. Windows firewall tool requires deliberate administrator confirmation and uses Private profile, LocalSubnet, the Node.js program and configured port. Stream Deck uses an optional separate loopback bearer token; never publish it. Local controls and VR feed are OFF on startup; stop competing VR publishers before enabling the feed.

The separately gated experimental relay only accepts fixed manual status choices and simulated exercises, not actual SDK telemetry; individual member tokens are revocable and latest reports expire after 15 minutes. Relay HTTPS protects transport, not end-to-end data. OFF recommended; not approved for live SDK sharing. The node sends no actual telemetry to the hosted site, relay or UEX. UEX price lookups are explicit and contain only a fixed public reference request. Keep the relay backend on loopback and limit access to the external HTTPS reverse proxy.

Before use, verify checksums, scan packages and keep your OS/runtime patched. The 0.8.0 release is a community test; automated tests are not an independent malware audit or production security certificate.
