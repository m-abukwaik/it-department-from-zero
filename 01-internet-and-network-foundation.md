# 01 · Internet and Network Foundation

Everything in IT depends on the network. This phase delivers reliable internet and a secure, segmented network at every location.

## Goal
- Every location online, with a **backup internet line** where work is critical
- A **segmented** network (staff, guests, cameras, management)
- Central management and monitoring
- Documented, so anyone can understand it

---

## Step 1: Map the locations
| Location type | Typical needs |
|---|---|
| Main office | Fast, stable internet; backup line; good Wi-Fi |
| Branch office | Same standard, smaller scale |
| Industrial / project site | Rugged equipment, long distances, power issues |
| Remote camp / accommodation | Many users, fair sharing, guest-style access |
| Remote / mobile users | Secure VPN access |

---

## Step 2: Internet connectivity
| Decision | Recommendation |
|---|---|
| Primary line | Fiber or dedicated internet (DIA) where available |
| Backup line | A **different provider and technology** (e.g. fiber + 5G/LTE) |
| Remote locations | 5G/LTE with external antennas, microwave links or satellite |
| Contracts | Check the SLA, support hours, static IP, installation time |

> Two lines from the **same provider** often fail together. Diversify.

---

## Step 3: Choose the network platform
| Option | Strengths | Consider when |
|---|---|---|
| **Cloud-managed** (e.g. Cisco Meraki) | Central dashboard, easy multi-site, fast rollout | Several sites, small IT team |
| **Router-based** (e.g. MikroTik) | Very flexible, low cost, powerful | Budget limits, advanced traffic control |
| Mixed | Best of both | Different needs per site |

> One standard per site type keeps support simple.

---

## Step 4: Design the network
### VLAN plan (example)
| VLAN | Purpose |
|---|---|
| 1 | Management (switches, APs) |
| 10 | Staff |
| 20 | Guests (isolated) |
| 30 | Cameras / CCTV |
| 40 | Servers / attendance devices |

### Core rules
- Guests **never** reach internal networks
- Cameras talk only to the recorder (NVR)
- Admin access to network devices only from IT
- Unique IP ranges per site (needed for VPN later)

---

## Step 5: Build it
| Task | Guide |
|---|---|
| Firewall / router setup | [MikroTik first setup](https://github.com/m-abukwaik/mikrotik-playbook/blob/main/00-first-time-internet-setup.md) · [Meraki first setup](https://github.com/m-abukwaik/meraki-playbook/blob/main/00-first-setup-claim-devices.md) |
| Dual internet + failover | [MikroTik dual WAN](https://github.com/m-abukwaik/mikrotik-playbook/blob/main/03-dual-wan-load-balancing-failover.md) · [Meraki traffic shaping](https://github.com/m-abukwaik/meraki-playbook/blob/main/10-traffic-shaping.md) |
| VLANs + DHCP | [Meraki VLANs](https://github.com/m-abukwaik/meraki-playbook/blob/main/02-vlans-and-dhcp.md) |
| Staff + guest Wi-Fi | [Staff Wi-Fi](https://github.com/m-abukwaik/meraki-playbook/blob/main/04-staff-wifi-ssid.md) · [Guest Wi-Fi](https://github.com/m-abukwaik/meraki-playbook/blob/main/05-guest-wifi-isolated.md) |
| Fair bandwidth (camps) | [MikroTik PCQ](https://github.com/m-abukwaik/mikrotik-playbook/blob/main/04-fair-bandwidth-sharing-pcq.md) |

### Physical layer (often forgotten)
- **UPS** for firewall, switches and the server rack (at least 30 minutes)
- Labeled cables and ports
- Locked rack / room
- Cooling for the network room

---

## Step 6: Monitor
- Alerts for device offline, internet failover and config changes
- Weekly check: internet usage, top users, errors
- Monthly: firmware review

---

## Deliverables
- [ ] Internet at all locations (+ backup where critical)
- [ ] VLAN plan applied
- [ ] Guest isolation tested
- [ ] UPS on all network equipment
- [ ] Network diagram + IP plan documented
- [ ] Alerts working

## Lessons from the field
- **Test failover for real.** Unplug the main line during a quiet hour.
- **Remote sites need spare parts.** Keep a spare switch, AP and cables on site.
- **Document as you build.** Nobody remembers the IP plan 6 months later.

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
