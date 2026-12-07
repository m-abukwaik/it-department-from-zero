# Template 05 · IT Major Incident / Crisis Checklist

For serious IT incidents: site-wide outage, ransomware, data breach, server failure. Print it and keep it with the BCP. In a crisis, follow the list, don't improvise.

---

## Severity
| Level | Example | Who is informed |
|---|---|---|
| **SEV 1: Critical** | Ransomware, whole-site outage, data breach | IT Manager + top management **immediately** |
| **SEV 2: High** | One system / site down, many users affected | IT Manager + affected managers within 30 min |
| **SEV 3: Medium** | Partial service loss, workaround exists | Normal ticket + updates |

---

## Phase 1: First 15 minutes (Detect and assess)
- [ ] Note the **time** the incident started / was reported
- [ ] What's affected? (systems, sites, number of users)
- [ ] Decide the **severity** (table above)
- [ ] Start an **incident log** (time · action · who)
- [ ] Assign roles:
| Role | Name |
|---|---|
| Incident lead | `<IT Manager>` |
| Technical lead | `<Engineer / vendor>` |
| Communications | `<Manager / admin>` |
| Scribe (log) | `<Name>` |

## Phase 2: Contain (stop it getting worse)
### Ransomware / malware
- [ ] **Disconnect** infected devices from the network (cable + Wi-Fi). **Don't power them off** (keep evidence)
- [ ] Disable compromised accounts / reset passwords
- [ ] Block the malicious IPs / domains on the firewall
- [ ] Protect backups: **disconnect** backup storage if at risk
- [ ] Don't pay or contact attackers without management + legal

### Outage (internet / server / power)
- [ ] Check failover (backup internet, UPS, generator)
- [ ] Contact the vendor / ISP. Note the **ticket number** and ETA
- [ ] Activate workarounds (mobile hotspot for critical staff, cloud access, other site)

### Data breach / account compromise
- [ ] Block sign-in for the affected accounts; revoke sessions
- [ ] Check mailbox rules / forwarding added by the attacker
- [ ] Preserve logs (sign-in, firewall, email)
- [ ] Inform management (legal / regulatory reporting may apply)

## Phase 3: Communicate
- [ ] First message to management **within 30 min** (SEV 1)
- [ ] Users: what's affected, what to do, when the next update is
- [ ] Updates every **30–60 min** until resolved, even if "no change"

**Message template:**
    Subject: [IT Incident] <Service> unavailable – update #<n>
    What happened: <short description>
    Impact: <who / what is affected>
    What we're doing: <actions>
    What you should do: <instructions / workaround>
    Next update: <time>

## Phase 4: Recover
- [ ] Restore from **clean, verified** backups
- [ ] Rebuild infected devices (don't just "clean" them)
- [ ] Bring services back in priority order:
| Priority | Service |
|---|---|
| 1 | Internet / network / firewall |
| 2 | Identity / email |
| 3 | Business-critical apps |
| 4 | File shares / printing / others |
- [ ] Test with key users before announcing "resolved"
- [ ] Monitor closely for 24–72 hours

## Phase 5: Close and learn (within 5 working days)
- [ ] Post-incident report:
| Section | Content |
|---|---|
| Timeline | Start → detection → containment → recovery |
| Impact | Users, hours, data, cost |
| Root cause | Why it happened |
| What worked / what didn't | |
| Actions | Owner + due date for each fix |
- [ ] Update the BCP, runbooks and this checklist
- [ ] Share the lessons with management

---

## Emergency contacts (fill in and keep printed)
| Contact | Name | Phone | Email |
|---|---|---|---|
| IT Manager | | | |
| Top management | | | |
| ISP A support | | | |
| ISP B support | | | |
| Firewall / network vendor | | | |
| Server / backup vendor | | | |
| Security vendor | | | |
| Facilities / power | | | |

---
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager · [LinkedIn](https://www.linkedin.com/in/m-abukwaik)
