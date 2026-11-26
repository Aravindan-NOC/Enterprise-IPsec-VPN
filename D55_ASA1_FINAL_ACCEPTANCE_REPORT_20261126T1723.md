# D55 IPsec VPN — Final ASA1 Security Audit, Safe Remediation and Persistence Validation

**Date:** 26 November 2026  
**Packet Tracer:** 9.0.1.0858  
**Scope:** `C:\Users\swetha\Desktop\enterprise-security-network\D55_IPsec_VPN_Complete\`  
**Overall result:** **NOT FULLY ACCEPTED** — all network functions PASS, but the three ASA hardening settings are runtime-only (BLOCKED for persistence). No protected artifact was modified.

Credentials, plaintext passwords and password hashes are deliberately omitted from this report; all configuration excerpts were redacted before capture.

---

## 0. Protected files — baseline and final hashes

| File | Size | SHA-256 | Status |
|---|---|---|---|
| `enterprise-network_D55_ipsec_complete_20261115.pkt` (delivered artifact) | 427,966 | `0C9AEA2A130BF11D81E6AAC8BC1BB105E49C23C79945F0B9BF4462A059FE5A7F` | unchanged |
| `D55_IPsec_VPN_HARDENED-CANDIDATE.pkt` (previous candidate) | 430,832 | `D4E0CF5BC3D58B02B05D134647E40BAA9A2482CD732A41299C08E2559C9395D1` | unchanged |
| `D55_ASA1_FINAL_VALIDATED_WORKING_20261126T171125.pkt` (new working copy) | 431,406 | `B4358B8B9DDB16E13B741B644D15AA5FE3C6C0DB5EF048EDECB9203D56001C0F` | created, used for changes |
| `D55_IPsec_VPN_VALIDATED-CANDIDATE_20261126T172300.pkt` (new validated candidate) | 431,561 | `CC9A0A3130D56D6D2F850553F966E220564FCFCC221975B914D6D61D208DDE63` | created, delivered |

Supporting files (unchanged): `ASA1_HARDENING_REAPPLY.js` `669526D4…405822E`; `D55_ASA1_HARDENING_DELIVERY_REPORT_20261126.md` `A68DDC7F…6E7F8E999`; `D55_FINAL_DELIVERY_GUIDE_20261126.md` `B4BF743B…E704E84`; `D55_IPSEC_VPN_COMPLETION_REPORT.md` `F83521F5…33668C001`; `D55_IPSEC_VPN_FINAL_ACCEPTANCE_REPORT_20261126.md` `8DDD7C92…DAA3D968E`.

---

## PHASE 1 — Read-only baseline audit

Baseline was taken from a freshly opened `D55_IPsec_VPN_HARDENED-CANDIDATE.pkt` (80 devices / 96 links). All values below were read with supported PT APIs and CLI inspection only.

### ASA1 authentication

| Item | Baseline result |
|---|---|
| Enable authentication | A non-empty correct credential is required at the `Password:` prompt that follows `enable` at `ASA1>`. Blank input produced `Invalid password` (×3) then `Access denied.`, returning to `ASA1>`. |
| Native console prompt | `ASA1>` (user EXEC). **No console password and no console login** is configured — this is expected and was left unchanged. Pressing Enter at the initial screen simply returns another `ASA1>`. |
| Console vs enable prompt | The observed `Password:` prompt is **enable authentication**, not console login and not user-EXEC authentication. |
| Local username authentication | One local account (`netadmin`) present with a stored password (value redacted); `aaa authentication ssh console LOCAL` is configured. |
| SSH | `ssh 10.10.99.0 255.255.255.0 inside`; `ssh timeout 5`; untouched. |
| Runtime `service password-encryption` | **Off** after fresh open. |
| Runtime MOTD banner | **Absent** after fresh open. |
| Runtime enable secret getter | **Empty** after fresh open (startup config retains a legacy `enable password … encrypted` line; value redacted). |
| Config register | Normal (`1`), no password-bypass setting. |

### ASA interfaces, routes, NAT and ACLs

| Item | Baseline result |
|---|---|
| Active interfaces | `GigabitEthernet1/1` inside `10.0.1.1/29`; `1/2` outside `203.0.113.2/29`; `1/3` dmz `10.30.80.1/24`; `1/4` branch `10.0.2.1/30` — all up/up. `Management1/1` unassigned/administratively down. |
| Static routes | 6: default via `203.0.113.1`; `10.10.0.0/16` and `10.20.0.0/16` via `10.0.1.2` (primary) and `10.0.1.3` (backup); `10.40.10.0/24` via `10.0.2.2`. |
| NAT | 4 rules: two dynamic `inside→outside` (campus 10.10/16 and 10.20/16), two static `dmz→outside` (WEB1, MAIL1). |
| ACL | `OUTSIDE-IN` with 12 permit lines + explicit `deny ip any any`. |
| Access-group | `access-group OUTSIDE-IN in interface outside` — unchanged. |

### IPsec/IKE — supported inspection method

The supplied `show running-config` view did not display crypto configuration because **ASA1 is not a VPN endpoint**; the tunnel terminates on the IOS routers EDGE and BR1-R. Crypto configuration was verified by supported native CLI reads on those routers (`show crypto map`, `show crypto isakmp policy`, `show crypto ipsec transform-set`) and by inspecting their startup configuration. **Nothing was recreated.**

| Parameter | EDGE | BR1-R |
|---|---|---|
| Crypto map | `VPN-MAP 10 ipsec-isakmp`, applied to `GigabitEthernet0/0/1` | same, applied to `GigabitEthernet0/0/1` |
| Peer | `198.18.1.2` | `198.51.100.2` |
| IKE policy 10 | AES-256, SHA-1 (Secure Hash Standard), pre-share, DH group 2, lifetime 86400 s | identical |
| Transform set | `TS-BR1` = `esp-aes 256 esp-sha-hmac`, tunnel mode | identical |
| PFS | Yes (group 2) | Yes (group 2) |
| Crypto ACL 110 | `10.10.0.0/16 ↔ 10.40.10.0/24`, `10.20.0.0/16 ↔ 10.40.10.0/24` | mirrored |
| Pre-shared key | present, value redacted | present, value redacted |

### Baseline functional state

| Check | Result |
|---|---|
| OSPF | **10/10 FULL** after convergence (CORE1 3, CORE2 3, DC-SW1 2, DC-SW2 2) |
| IKE / IPsec SAs | `QM_IDLE … ACTIVE` on both peers; 2 ACTIVE IPsec SAs per peer; encaps/decaps increasing bidirectionally (EDGE 6/7, BR1-R 7/6 at baseline read) |
| Branch→HQ / HQ→Branch | warm-up loss first, then 4/4 and 4/4 |
| Branch→DMZ | 0/4 — denied by design |
| Campus→external NAT / ASA transit / campus DNS | 4/4, 4/4, 4/4 after warm-up |
| Simulation PDU | branch→HQ and campus→WEB1 `clean: true`, 15/15 frames, 0 failures |

---

## PHASE 2 — Safe ASA1 hardening

A new timestamped working copy was saved **before** any change (hash in §0), opened, and only the following were applied via PT's supported native device setters:

1. Non-empty enable credential retained as a real scrypt hash (value never displayed; existing credential reused).
2. `service password-encryption` enabled.
3. Professional warning MOTD banner configured.

**Not changed:** console authentication (left at no-password), SSH authentication/access list, local username account, VPN, routing, NAT, ACLs, interfaces, OSPF, DHCP, DNS or server services.

Immediate verification: re-apply `OK`, security audit `secure: true` with `{high:0, medium:0, low:0}` and zero findings. The script was previously proven idempotent and to leave the startup configs of ASA1, EDGE, BR1-R, CORE1 and R1 byte-identical.

---

## PHASE 3 — Regression after hardening (on the working copy)

| # | Test | Result | Status |
|---|---|---|---|
| 1 | OSPF neighbours | 10/10 FULL | PASS |
| 2 | IKE and IPsec SAs | ACTIVE on EDGE and BR1-R; 2 ACTIVE SAs per peer, counters increasing | PASS |
| 3 | Branch→HQ | 4/4 | PASS |
| 4 | HQ→Branch | 4/4 | PASS |
| 5 | Branch→DMZ | 0/4 (denied by design, policy unchanged) | PASS |
| 6 | Campus→external NAT | 4/4 | PASS |
| 7 | ASA branch transit (→ `198.18.1.1`) | 4/4 | PASS |
| 8 | Campus DNS (`10.20.70.10`) | 4/4 | PASS |
| 9 | DHCP and server services | DHCP leases acquired; DNS+DHCP on DNS1, HTTP/WEB, SMTP/MAIL, FTP, syslog, NTP all enabled | PASS |
| 10 | Simulation PDU | branch→HQ and campus→WEB `clean: true`, 15/15, 0 failures | PASS |

Note: first packets after a fresh open can be lost while OSPF converges, DHCP re-leases and IKE negotiates. Results above are the settled values after warm-up; no policy was changed to obtain a positive result.

---

## PHASE 4 — Save, close and reopen persistence test

The working copy was saved, closed and reopened (the PT application also had to be restarted when the automation bridge dropped during this sequence; file integrity was re-verified afterwards). All Phase 3 checks were repeated on the **reopened** file.

### Authentication after reopen

| Check | Result | Status |
|---|---|---|
| Console | Starts at `ASA1>` with no password prompt; Enter returns `ASA1>` | PASS (expected) |
| Enable | `enable` → `Password:` → blank → `Invalid password` ×3 → `Access denied.` → `ASA1>` | PASS (blank rejected; non-empty credential required) |
| Running configuration | ASA1: 4 interfaces, 6 routes, 13 ACL lines, 4 NAT rules, 1 access-group; SSH/AAA lines unchanged | PASS |
| Hardening audit | `secure: false`; findings `NO_ENABLE_SECRET` (high), `NO_SERVICE_PASSWORD_ENCRYPTION` (medium), `NO_BANNER_MOTD` (low) | **BLOCKED** |

### Network functions after reopen

| Check | Result | Status |
|---|---|---|
| OSPF | 10/10 FULL | PASS |
| IKE / IPsec | ACTIVE on both peers; 2 ACTIVE SAs each; counters increasing | PASS |
| Branch→HQ / HQ→Branch | 4/4 / 4/4 after warm-up | PASS |
| Branch→DMZ | 0/4 denied | PASS |
| Campus→external NAT / ASA transit / campus DNS | 4/4 / 4/4 / 4/4 | PASS |
| Simulation PDU | both flows `clean: true`, 0 failures | PASS |

The new validated candidate was also saved, closed and reopened independently: 80 devices / 96 links intact, OSPF 10/10 FULL, branch↔HQ connectivity restored after warm-up — and the same three hardening findings reappeared.

---

## PHASE 5 — Delivery and status

### New files
- `D55_ASA1_FINAL_VALIDATED_WORKING_20261126T171125.pkt` — new working copy used for all changes.
- `D55_IPsec_VPN_VALIDATED-CANDIDATE_20261126T172300.pkt` — new validated candidate (hash in §0).
- `D55_ASA1_FINAL_ACCEPTANCE_REPORT_20261126T1723.md` — this report.
- `D55_ASA1_FINAL_DELIVERY_GUIDE_20261126.md` — short operating guide.

### Itemised verdict

| Item | Verdict |
|---|---|
| Baseline audit and supported crypto inspection | PASS |
| Protected file preservation | PASS |
| Runtime enable credential / SPE / MOTD after remediation | PASS |
| Console authentication unchanged; SSH unchanged; local account retained | PASS |
| VPN/routing/NAT/ACL/interface/service preservation | PASS |
| All Phase 3 regression tests | PASS |
| Save/reopen network-function persistence | PASS |
| Save/reopen ASA hardening persistence | **BLOCKED** |
| Full acceptance | **NOT CLAIMED** |

### Packet Tracer limitations

1. PT 9.0.1.0858 does not serialise ASA1 enable secret, `service password-encryption` or MOTD into the `.pkt`; `serializeToXml()` has no fields for them, and startup-config text is stored but never parsed at load. Verified with a control test (`hostname` written to NVRAM did not change the live hostname after reopen).
2. The PT ASA CLI ignores `enable secret`, `service password-encryption` and `banner motd` lines; the supported native setters work only for the live session.
3. ASA1 is not the IPsec endpoint; crypto is configured on EDGE/BR1-R and must be inspected there with `show crypto …`.
4. Dynamic IKE/IPsec SAs and DHCP leases are not persisted; the first packets after open can be lost while SAs re-negotiate and OSPF/DHCP converge.
5. Reaching `ASA1#` in a session does not prove the enable secret was stored persistently.

### Conclusion

All persistent network functions PASS after save/close/reopen. The ASA hardening is real but **runtime-only**, therefore this project is **NOT FULLY ACCEPTED**. The protected delivered artifact and previous candidate were not modified.
