# Local Operations 0.7.2 — experimental relay (compatible with 0.8.0 public Alpha)

The relay package is unchanged in 0.8.0. Reuse existing test deployments and tokens; no node-side relay upgrade is necessary.

This is a free, non-commercial development and discussion tool for a private test group. It relays **only explicitly selected manual coordination reports and fixed synthetic exercise presets**. It cannot accept live SDK telemetry, raw game frames, credentials, arbitrary text, remote commands or arbitrary telemetry values. It is not approved by CIG for live player telemetry sharing. Do not use with real telemetry. Reports are held in memory for up to 15 minutes; no database, analytics or storage of reports. The relay operator can see reports; TLS protects transport, not end-to-end encryption. One isolated private group per instance, up to 64 separate member tokens. The Windows node works without this relay.

## One Linux VM or Proxmox container

You can use a small dedicated Linux VM/LXC on Proxmox. Obtain Node.js 22 LTS or newer and Caddy from their official sources or trusted OS packages; no npm dependencies are required for this relay. Keep your server patched. Use a DNS hostname you control and a normal TLS certificate (Caddy can provision this). Only Caddy should accept external connections on 443, with 80 only if needed for certificate issuance/redirect. Do not forward 3920 or 3941, expose the Proxmox management network, or put this on a public shared development service. The relay binds only to 127.0.0.1:3941; Caddy must run on that same VM. You can use an appropriately configured private VPN instead of public ingress, but HTTPS with a certificate trusted by each Windows node is mandatory. No self-signed certificate bypass is provided.

### Start as a normal restricted user for a test

1. Extract the separate relay ZIP and enter its extracted root.
2. Create a private directory outside the extracted files. Provision initial members with a different token for each participant. Run as a non-root service user; issue/revoke tokens one at a time:

```sh
umask 077
mkdir -p "$HOME/.localops-relay"
node relay/relay-admin.mjs init "$HOME/.localops-relay/members.json"
node relay/relay-admin.mjs add "$HOME/.localops-relay/members.json"
node relay/relay-admin.mjs add "$HOME/.localops-relay/members.json"
node relay/relay-admin.mjs list "$HOME/.localops-relay/members.json"
export LOCALOPS_RELAY_MEMBERS="$HOME/.localops-relay/members.json"
node relay/relay.mjs
```

Each `add` prints the random member identifier and individual token once. Send each token privately to its intended member, never through public issues or a group chat. The member file contains only member IDs and token hashes; keep it private and backed up securely. Do not place it in a repository, or log or display credentials in public. To revoke a member:

```sh
node relay/relay-admin.mjs revoke "$HOME/.localops-relay/members.json" member-REPLACE_WITH_REAL_ID
```

The relay reloads credentials per request; revocation removes access and the member's report on the next authenticated request. To rotate a credential, revoke it and provision a new one. Do not share tokens between participants.

3. Configure Caddy using the included `relay/Caddyfile.example`, substituting your real hostname. Run Caddy's configuration validation and deploy it according to your existing server setup. Do not overwrite an existing multi-site Caddy configuration. The local backend health endpoint is available at `http://127.0.0.1:3941/healthz`. Verify your HTTPS URL and certificate from another trusted device before giving access to testers. Do not proceed if certificate verification fails.

For a permanent service, the optional `relay/localops-relay.service.example` uses a dedicated service user and the paths `/opt/localops-relay` and `/var/lib/localops-relay/members.json`. Create those paths and configure ownership for the restricted service user, provision the member file there, change the Node binary path if necessary, then install the unit as appropriate. These examples are not an automatic Proxmox installer; actual installation and certificate issuance need testing on your server.

## Connect each Windows node

Open http://127.0.0.1:3920/connect on the gaming PC, click **Configure experimental relay and group board**, and read the warning. Enter the **HTTPS origin** of your relay (e.g., https://relay.example.com) and your own individual token. Check the acknowledgement and enable. The setting starts OFF on every node restart and is not persisted. Enabling makes no network request until you choose to send or refresh.

- **Manual coordination:** choose role, readiness and intent, then explicitly send.
- **Synthetic telemetry exercise:** choose a fixed simulation and send. Every receiving board labels it **SIMULATED · NOT GAME DATA**.
- **Refresh:** read latest permitted reports from the same private test group.
- **Withdraw my report:** delete your current report from the relay.
- **Disable communications:** stops further requests, cancels active requests and clears the local board. An already-delivered report expires after 15 minutes; withdraw first to remove it immediately.

Stopping the relay clears all reports. Revoking a member does not revoke another participant's credentials. This is an experimental service; use an access-restricted test group only, monitor availability and do not use sensitive organisation data. Live game telemetry remains local, independent of the relay. The node will refuse plaintext HTTP, invalid certificates and redirects.

## Verification and limits

The relay has no external npm dependencies. The design has been exercised with two authenticated synthetic clients and manual reports; checks cover membership, revocation, expiry, access isolation, disabled state, rejected SDK fields, HTTPS trust and redirect refusal. Real Proxmox deployment, public certificate issuance and physical Windows/game testing remain outstanding. The group board is a development prototype, not a production identity or fleet management system.

See the public project's security and privacy instructions. See CIG's separate [SDK developer terms](https://github.com/cig-oss/starcitizen-sdk/blob/main/LICENSE). Only developers who are entitled and authorised to operate the applicable data may do so. Independent, unofficial and free.
