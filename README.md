# D55 – Enterprise Network with Site-to-Site IPsec VPN

A Cisco Packet Tracer enterprise networking project that connects Head Office and Branch Office environments through a site-to-site IPsec VPN.

> **Project status:** Network functionality verified with limitations. This is an educational Packet Tracer simulation, not a production deployment.

## Project overview

The topology contains 80 devices and 96 links (as recorded during the final acceptance review). It includes enterprise routing, campus segmentation, data-centre services, a DMZ, perimeter security, and a branch connection over a simulated WAN.

## Technologies and features

- OSPF dynamic routing
- Site-to-site IPsec VPN (IKE and IPsec Security Associations)
- VLAN segmentation and inter-VLAN routing
- Dual-core routing paths and EtherChannel
- Firewall interfaces, ACL-based traffic policy, and NAT
- DHCP and DNS services
- DMZ and internal server networks
- Supporting enterprise services including HTTP, FTP, SMTP, Syslog, and NTP (service states inspected)

## Verification summary

The final read-only acceptance report recorded:

| Area | Result |
|---|---|
| OSPF | 10/10 adjacencies reached FULL |
| Routing | No convergence gaps reported after convergence |
| IPsec VPN | IKE reached QM_IDLE; 2 active IPsec SAs on each peer after traffic |
| HQ ↔ Branch | Bidirectional connectivity: 4/4 after warm-up |
| NAT | External connectivity: 4/4 after warm-up |
| Campus → DMZ | Connectivity: 4/4 |
| DNS | WEB1 resolved to 10.30.80.10 through the configured DNS service |
| DHCP | 32 leases reported across configured pools |
| Save/reopen regression | Core routing, VPN, connectivity, DNS and DHCP checks passed on a disposable test copy |

Initial packet loss during ARP learning or VPN negotiation may occur; the recorded connectivity results were taken after warm-up.

## Known limitations

- Full per-PDU Simulation Mode verification was **not completed**. Simulation event traces could not be isolated reliably, so no overall Simulation Mode PASS is claimed.
- Certain ASA hardening settings (enable secret, password encryption, and MOTD banner) did not persist after saving and reopening in the tested Packet Tracer version.
- Some application-level transactions were not independently tested; service states were inspected where noted.
- Branch-to-DMZ traffic is intentionally denied by the configured inbound ACL policy.

## Repository contents

The repository is intended to contain:

- The validated Cisco Packet Tracer `.pkt` project file
- Network topology and VPN architecture screenshots
- Verification and delivery reports

The binary Packet Tracer project and screenshots must be added separately after checking them for credentials and other sensitive configuration data.

## Security and responsible use

This is a learning project. Do not reuse any lab credentials or cryptographic keys in real environments. Before publishing the `.pkt` file, inspect it for passwords, pre-shared keys, and other sensitive configuration. Redact such material from screenshots and reports.

## Author

**Aravindan V**  
B.E. Computer Science and Engineering (Cyber Security)

## Tools

- Cisco Packet Tracer 9.x
