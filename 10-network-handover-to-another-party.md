# 10 · Network Handover to Another Party

A site, camp or building is handed over to another company, client or contractor. The network keeps running for them, but **your company's access, data and responsibility must end cleanly**.

## Goal
- The new owner receives a **working, documented** network
- All of **your company's** access, rules and data are removed
- Credentials are **changed by the new owner**
- Responsibility transfer is **written and acknowledged**

---

## Phase 1: Before the handover

### 1.1 Agree on scope (in writing)
| Question | Example answer |
|---|---|
| What equipment is handed over? | Router, switches, APs, cabling, rack, UPS |
| What stays with your company? | Laptops, servers, licenses, cloud accounts |
| Handover date and time | `<date>` |
| Who signs for each side? | `<your IT manager>` / `<their representative>` |
| Support after handover? | None / limited period / paid |

### 1.2 Full backup (for your records)
- Export the configuration of every device (see [MikroTik Backup](https://github.com/m-abukwaik/mikrotik-playbook/blob/main/01-backup-and-restore.md))
- Store it in **your** archive, then remove any copies stored on their side that contain your company details

### 1.3 Inventory
| Device | Model | Serial | Location | Status |
|---|---|---|---|---|

---

## Phase 2: Remove your company's footprint
| Item | Action |
|---|---|
| **Your admin accounts** | Delete them (keep one temporary account only until the handover is signed) |
| **Remote access** | Remove WinBox / VPN / port-forward rules that allow **your** offices or IPs in |
| **Rules for your systems** | Remove firewall rules, routes and NAT pointing to **your** servers (HR, attendance, file servers) |
| **Special device rules** | Remove priority / exemption rules for **your** devices (e.g. exam PCs, VPN phones) |
| **Identity / names** | Change the device identity / hostname from your company name to a neutral one |
| **Monitoring** | Remove the devices from your monitoring, alerts and cloud dashboards |
| **Cloud-managed devices** | Release / unclaim them from your organization (if handed over) |
| **Internet line** | Confirm whose ISP contract is used; cancel or transfer yours |
| **Wi-Fi** | Change the SSID names / passwords that identify your company |

> **Rule:** after the handover, nothing on that network should be able to reach your company, and nothing of yours should depend on it.

---

## Phase 3: What the new owner receives
| Document | Contents |
|---|---|
| Network diagram | Devices, links, VLANs |
| IP plan | Subnets, gateways, static IPs |
| Device list | Model, serial, location, firmware |
| Access details | Temporary admin credentials (sent **separately** from the documents) |
| Notes | Known issues, ISP contact, support contacts |

---

## Phase 4: Credentials (the most important step)
1. Send temporary credentials **separately** (e.g. documents by email, passwords by phone / secure message).
2. Ask the new owner in writing to **change all passwords immediately**: device admin, Wi-Fi, VPN.
3. Delete your last temporary account after they confirm.

---

## Phase 5: Sign-off
A short handover email / letter, acknowledged by both sides:
- Date and time of handover
- Equipment list (attached)
- "As of `<date>`, `<your company>` has no access and no responsibility for this network"
- Request to change all passwords
- Signatures / written confirmation

Copy your manager.

---

## Checklist
- [ ] Scope agreed in writing
- [ ] Config backups archived (yours)
- [ ] Inventory completed
- [ ] Your admin accounts, remote access and rules removed
- [ ] Device names / SSIDs neutral
- [ ] Removed from your monitoring / cloud
- [ ] Documentation delivered
- [ ] Credentials sent separately and **changed by the new owner**
- [ ] Sign-off received
- [ ] Your last account removed

## Lessons from the field
- **Remove access before you need to.** Old rules pointing to your servers are a security hole once the site isn't yours.
- **Get it in writing.** "Who is responsible?" is the first question after the next outage.
- **Leave it working.** A clean, documented handover protects your company's reputation.

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
