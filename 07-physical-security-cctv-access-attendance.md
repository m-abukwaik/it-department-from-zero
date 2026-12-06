# 07 · Physical Security: CCTV, Access Control and Attendance

Protect people, equipment and sites, and give HR reliable attendance data, with systems that IT can manage and support.

## Goal
- CCTV coverage of entrances, server / network rooms and key areas
- Access cards / biometrics for controlled doors
- Attendance data feeding HR automatically
- Everything on a separate, secured network

---

## Step 1: Requirements
| Ask | Who |
|---|---|
| Which areas must be covered / controlled? | Management, security |
| Recording retention (e.g. 30 / 60 / 90 days)? | Management, client / legal rules |
| Who can view live / recorded video? | Management, security |
| Attendance rules: shifts, overtime, sites | HR |
| Integration needed (payroll, HR reports)? | HR, finance |

## Step 2: CCTV
| Decision | Recommendation |
|---|---|
| Cameras | IP cameras, PoE, IR for night, weather-rated outdoors |
| Recording | NVR sized for retention (cameras × resolution × days) |
| Network | Own **Cameras VLAN**: cameras talk only to the NVR |
| Remote viewing | Through **VPN**, or restricted port forwarding from trusted IPs only |
| Power | NVR + PoE switch on **UPS** |

> Change **default camera passwords** and update firmware. Cameras are a common way in for attackers.

## Step 3: Access control
| Option | Use |
|---|---|
| Card / fob | Offices, general doors |
| Biometric (fingerprint / face) | Server rooms, restricted areas, attendance |
| PIN + card | High-security rooms |

- Access levels by **role** (staff, IT, management, visitors)
- Leavers removed **the same day** (part of the leaver process)
- Door event logs kept and reviewed

## Step 4: Attendance
| Item | Recommendation |
|---|---|
| Devices | Biometric terminals at each site entrance |
| Software | Central attendance server / cloud system |
| Network | Devices on a dedicated VLAN; fixed IPs |
| Data flow | Devices → attendance system → HR reports / payroll export |
| Multi-site | All sites report to one central system (via VPN or cloud) |

### When moving the attendance server
1. Back up the database and settings
2. Install on the new server, then restore
3. Point **every device** to the new server IP / port
4. Confirm each device is online and logs are syncing
5. Compare a day of records old vs new

## Step 5: Security of the security systems
- Separate VLANs (cameras, access, attendance)
- No direct internet access for devices
- Admin access only from IT
- Regular firmware updates
- System backups (configs + databases)

---

## Deliverables
- [ ] Coverage plan approved
- [ ] CCTV installed, recording, retention verified
- [ ] Access control with role-based levels
- [ ] Attendance devices online at all sites
- [ ] HR receiving attendance reports
- [ ] Segmented networks + backups

## Lessons from the field
- **Label every device with its IP and location.** Remote troubleshooting becomes easy.
- **Test the leaver flow on doors,** not just on accounts.
- **Check retention after go-live.** A full disk silently stops old recordings.

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
