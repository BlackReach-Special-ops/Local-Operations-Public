# Security and privacy

This public Alpha does not have a production security certification. Live Star Citizen, physical devices, Windows installation and independent hosting testing remain outstanding.

Use the official CIG SDK locally. Do not expose TCP 3920 to the internet or public Wi-Fi; paired LAN displays use unencrypted HTTP and must only be used on a trusted private network. Local game actions, LAN access and the separate experimental communications connection default to off. The experimental relay accepts only fixed manual status choices and synthetic scenarios. It authenticates per-member tokens via HTTPS, supports revocation and stores reports in memory for up to 15 minutes. The relay operator can see reports (HTTPS transport, not end-to-end encryption). Never share live SDK data, CIG passphrases, relay tokens or remote game commands. Keep the relay backend on loopback and do not expose the gaming node or relay backend port. Never post passphrases, raw telemetry, credentials, invitations or other private data in public Issues.

For confidential security and privacy concerns, contact the community through the existing published [Scrapyard Wars privacy contact](https://scrapyardwars.com/privacy-policy/). Send a short description and redacted reproduction steps, not secrets or raw player data. Please allow an opportunity to investigate and coordinate a fix before publishing details that may put players at risk.

For ordinary non-sensitive bugs and feature suggestions, use the repository's Issues tab.
