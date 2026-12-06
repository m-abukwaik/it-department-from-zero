# 09 · Documentation, Reporting and KPIs

Make IT visible and transferable: everything documented, performance measured, and management informed with a short monthly report.

## Goal
- Anyone qualified could take over IT using the documentation
- Management sees IT value in numbers, monthly
- Decisions are based on data, not feelings

---

## Part 1: Documentation

### What to document
| Document | Contents |
|---|---|
| **Network diagram** | Sites, internet lines, firewalls, switches, VLANs |
| **IP plan** | Subnets, gateways, fixed IPs per site |
| **Asset register** | Every device: ID, serial, user, location, warranty |
| **Credentials vault** | All admin accounts (in a password manager, never in documents) |
| **Vendor + license registers** | See phase 08 |
| **Procedures (runbooks)** | Joiner, leaver, backup restore, failover test, firmware upgrade |
| **BCP / DR plan** | See phase 05 |
| **Change log** | What changed, when, by whom, why |

### Where
- One central, access-controlled location (e.g. a SharePoint "IT" site)
- Version history on
- An offline copy of the BCP + emergency contacts

> Rule: **if it's not documented, it's not done.**

---

## Part 2: KPIs that matter
| Area | KPI | Target (example) |
|---|---|---|
| Availability | Internet / core systems uptime | ≥ 99.5% |
| Service desk | Tickets resolved within SLA | ≥ 90% |
| Service desk | User satisfaction | ≥ 4 / 5 |
| Security | MFA coverage | 100% |
| Security | Awareness training completion | ≥ 95% |
| Security | Phishing simulation click rate | Trend ↓ |
| Devices | Compliant / encrypted devices | 100% |
| Backup | Successful backups / restore tests passed | 100% |
| Finance | Spend vs budget | Within ±5% |

---

## Part 3: The monthly IT report (1 page)
| Section | Content |
|---|---|
| **Summary** | 3 lines: what went well, what didn't, what's next |
| **KPIs** | The table above, with 🟢🟡🔴 |
| **Incidents** | Major incidents + root cause + fix |
| **Projects** | Progress of current projects (% / milestones) |
| **Risks** | Top 3 risks + mitigation |
| **Budget** | Spent vs plan, upcoming renewals |
| **Decisions needed** | Clear asks for management |

> Keep it **one page**. Management reads summaries, not details.

---

## Part 4: Continuous improvement
- **Monthly:** review KPIs and top ticket categories → pick 1 improvement
- **Quarterly:** review risks, vendors, security posture
- **Yearly:** refresh the roadmap and budget with management

---

## Deliverables
- [ ] Network diagram + IP plan
- [ ] Asset, vendor and license registers up to date
- [ ] Credentials vault in use
- [ ] Core runbooks written
- [ ] KPI set agreed with management
- [ ] Monthly 1-page IT report running

## Lessons from the field
- **Numbers win budgets.** "Tickets down 30%" beats "IT is working hard".
- **Report problems early,** with a plan. Management trusts IT that's honest.
- **Documentation is a gift to your future self.** And to whoever comes after you.

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
