# CLI Rosetta v2

Syntax-only, offline-first CLI reference for Cisco IOS-XE, Arista EOS, and Juniper Junos with dynamic firmware delta-pack syncing.

## Changes in v4 Bundle
- Added an on-page Placeholder Legend reminding users to replace `<ip address>` and `<prefix>` (plus interface, VRF, and VLAN tokens) with their own values before applying commands.
- IP address and CIDR prefix auto-detection remain disabled in `extractTokens()`.
- Includes `.gitignore` to keep local editor/OS artifacts out of Git history.
