# 04 · Security Baseline: MFA, Email Protection and Awareness

The minimum security every company needs from the start, focused on the attacks that actually happen: phishing, stolen passwords and lost devices.

## Goal
- Accounts protected (MFA, no shared admins)
- Email filtered for phishing and malware
- Devices protected and patched
- Users trained to spot attacks
- Clear, simple security policies

---

## Layer 1: Identity (stops most attacks)
| Control | Status |
|---|---|
| MFA for **all** users | Required |
| Separate admin accounts, least privilege | Required |
| Legacy authentication blocked | Required |
| Password manager / vault for IT credentials | Required |
| Conditional Access (location, device compliance) | Recommended |

## Layer 2: Email
| Control | Why |
|---|---|
| **SPF, DKIM, DMARC** on `<your-domain>` | Stops attackers spoofing your domain |
| Anti-phishing + safe links / attachments (e.g. Defender for Office 365) | Blocks malicious links and files |
| External email warning tag | Users see "External" on outside emails |
| Block auto-forwarding to external addresses | Prevents silent data theft |

## Layer 3: Devices
| Control | Why |
|---|---|
| Endpoint protection (e.g. Microsoft Defender) on every device | Malware / ransomware protection |
| Automatic OS + app updates | Closes known holes |
| BitLocker encryption | Lost laptop ≠ lost data |
| No local admin for users | Stops most malware installs |

## Layer 4: Network
| Control | Why |
|---|---|
| Firewall with content filtering | Blocks malicious and unwanted sites |
| Guest Wi-Fi isolated | Visitors can't reach company systems |
| Admin interfaces not exposed to the internet | No easy targets |
| VPN for remote access (no open RDP) | Safe remote work |

## Layer 5: People (security awareness)
Roll it out in phases:
| Phase | Action |
|---|---|
| 1 | Short training modules for all staff (phishing, passwords, safe browsing) |
| 2 | Track completion and remind those who haven't finished |
| 3 | **Phishing simulations**: realistic test emails |
| 4 | Extra training for users who click; repeat quarterly |

> Start with training before simulations. Users should learn first, then be tested.

---

## Policies (keep them short and readable)
- [ ] Acceptable use policy (devices, internet, email)
- [ ] Password + MFA policy
- [ ] Data protection / classification policy
- [ ] Remote work + VPN policy
- [ ] Incident reporting: "If in doubt, report to IT"

## Internal vulnerability checks
- Quarterly scan of internal networks for open ports, old systems and default passwords
- Fix findings by risk: critical first
- Keep a simple findings register

---

## Deliverables
- [ ] MFA 100%
- [ ] SPF / DKIM / DMARC + email protection
- [ ] Endpoint protection + updates on all devices
- [ ] Awareness training launched
- [ ] Core policies approved and shared
- [ ] First internal vulnerability check done

## Lessons from the field
- **MFA alone blocks most account attacks.** Do it first.
- **Make reporting easy.** A "Report phishing" button gets more reports than any policy.
- **Celebrate good catches.** Users who report phishing should be thanked, not ignored.

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
