# COSMAS TECH — WireGuard to MikroTik Script Generator

A static, browser-only tool that reads a wg-easy WireGuard client `.conf` file and generates a RouterOS v7 `.rsc` onboarding script.

## Privacy and security

- The browser reads the selected file locally. There is no backend, analytics, cookies, external libraries, or network requests in the app.
- The WireGuard configuration is not uploaded, saved, or transmitted by the app.
- The generated RouterOS script contains the client's private key and may contain a preshared key. Treat the generated file as a secret.
- The generated `cosmas` account has a predictable temporary password. Change it immediately after the first login; do not leave `cosmas/cosmas` in production.
- Never commit real `.conf` files, private keys, preshared keys, or generated `.rsc` files to this public repository.

## Publish with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then click **Save**.
4. Wait for GitHub Pages to publish. The site URL will be shown on that page.

## Use

1. In wg-easy, create a new client/peer for the MikroTik and download its configuration.
2. Open the published page and select the downloaded `.conf` file (or paste its contents).
3. Enter a router label and confirm the management server address and API port.
4. Generate, review, and download the `.rsc` file.
5. Upload the downloaded `.rsc` file to the MikroTik using WinBox **Files**, then run `/import file-name=your-file.rsc` from the RouterOS Terminal. You can also use `/tool fetch` for a script hosted at an HTTPS URL, but never place a generated WireGuard `.rsc` containing private keys in this public repository.

## What the generated script configures

- RouterOS WireGuard interface (default name: `wg-vps`) using the client private key and MTU.
- Client IPv4/IPv6 address(es) from the `[Interface]` Address field.
- Peer public key, optional preshared key, endpoint, AllowedIPs, and persistent keepalive.
- A narrow route to the configured VPS WireGuard address only (default `10.251.0.1/32`) through the WireGuard interface.
- A RouterOS full-access user named `cosmas` with the temporary password `cosmas`, created only if that username does not already exist. The generator does not overwrite an existing `cosmas` account.
- RouterOS API service (default TCP 8728), restricted to the configured VPS WireGuard address and set to VRF `main`.

It does **not** configure hotspot users, DHCP, firewall rules, default routes, WAN routing, RADIUS, or any VPS services.

## Important

- Intended for RouterOS v7. Review the generated script and verify your actual address allocation before importing.
- It deliberately stops if the requested WireGuard interface name already exists; it does not overwrite an existing interface.
- The management route is only to the VPS tunnel address; it does not route hotspot client traffic through the VPS.
- API exposure is restricted to the configured VPS tunnel address. Confirm this is appropriate for your Mikhmon/RADIUS deployment.
- A successful import does not prove a WireGuard handshake. Verify peer status and connectivity after import.

## Repository contents

- `index.html` — complete static application.
- `README.md` — project documentation.
