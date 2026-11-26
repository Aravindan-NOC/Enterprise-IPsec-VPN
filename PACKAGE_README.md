# GitHub Upload Package — D55 IPsec VPN

Repository target: `https://github.com/Aravindan-NOC/Enterprise-IPsec-VPN`

## Contents prepared
- `screenshots/D55_01_Enterprise_Network_Topology.png`
- `screenshots/D55_02_Site_to_Site_IPsec_VPN_FINAL.png`
- `screenshots/D55_03_IPsec_VPN_Verification.png`
- `D55_ASA1_FINAL_ACCEPTANCE_REPORT_20261126T1723.md`
- `D55_FINAL_DELIVERY_NOTE_20261126.md`

## Project file — deliberately NOT included
`D55_IPsec_VPN_VALIDATED-CANDIDATE_20261126T172300.pkt` was **not** copied into this package.
Read-only inspection found embedded credential material in the project file:
- ASA1: one `enable password` line and one local username password line (stored encrypted).
- EDGE and BR1-R: one IPsec pre-shared-key line each in the router startup configuration.

Publishing the `.pkt` as-is would expose these credentials. The package is therefore **BLOCKED** for the project file until credentials are rotated and the packet file is sanitized or the repository is confirmed private with acceptable risk.

## Known limitations documented in the acceptance report
- ASA1 enable secret, `service password-encryption` and MOTD are runtime-only in PT 9.0.1.0858 and must be reapplied after each open.
- Simulation Mode PDU traces could not be isolated reliably (accumulated event list).
- Dynamic IKE/IPsec SAs and DHCP leases re-negotiate/renew after open.

No plaintext password or stored hash is included in this package. Nothing has been uploaded to GitHub.
