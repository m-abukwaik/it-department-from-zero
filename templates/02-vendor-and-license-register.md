# Template 02 · Vendor and License Register

Know every supplier, contract and license, with renewal dates, so nothing expires by surprise.

## Part A: Vendor register
| Column | Description | Example |
|---|---|---|
| Vendor | Company name | `<Vendor A>` |
| Service / product | What they provide | Internet line · Site A |
| Contract number | Reference | `CT-2026-014` |
| Start date | DD/MM/YYYY | `01/01/2026` |
| End date | DD/MM/YYYY | `31/12/2026` |
| Auto-renew? | Yes / No + notice period | `Yes · 60 days` |
| SLA | Response / fix times | 4 h response · 8 h fix |
| NDA signed | Yes / No + date | `Yes · 05/01/2026` |
| Cost | Monthly / yearly | `<amount> / month` |
| Account manager | Name, phone, email | `<Name> · <phone>` |
| Support / escalation | Helpdesk + level-2 contact | `<support email> · <escalation contact>` |
| Rating (1–5) | Quarterly review score | `4` |
| Notes | Issues, history | Two outages in Q2, credit received |

### Example
| Vendor | Service | End date | SLA | NDA | Cost | Rating |
|---|---|---|---|---|---|---|
| `<ISP A>` | Internet · Head Office | 31/12/2026 | 4 h | Yes | `<amount>`/month | 4 |
| `<ISP B>` | Backup internet · Site A | 30/06/2027 | 8 h | Yes | `<amount>`/month | 3 |
| `<IT Supplier>` | Laptops + warranty | Per order | Next business day | Yes | Per order | 5 |
| `<Security Vendor>` | CCTV maintenance | 31/03/2027 | 24 h | Yes | `<amount>`/year | 4 |

---

## Part B: License register
| Column | Description | Example |
|---|---|---|
| Product | Software / service | Microsoft 365 Business Premium |
| License type | Subscription · Perpetual · Per device · Per user | `Subscription · Per user` |
| Quantity | Purchased | `120` |
| Assigned | In use | `112` |
| Free | Quantity − assigned | `8` |
| Cost | Per unit + total | `<amount> / user / month` |
| Billing | Monthly / Yearly | `Yearly` |
| Renewal date | DD/MM/YYYY | `01/02/2027` |
| Reminder date | Renewal − 60 days | `03/12/2026` |
| Purchased from | Vendor / reseller | `<Reseller>` |
| Owner | Who approves the renewal | IT Manager |
| Keys / portal | Where the keys or the admin portal are (not the keys themselves) | Admin portal · password vault |
| Notes | | Reclaim from leavers monthly |

### Example
| Product | Type | Qty | Assigned | Free | Renewal | Reminder |
|---|---|---|---|---|---|---|
| Microsoft 365 Business Premium | Per user / year | 120 | 112 | 8 | 01/02/2027 | 03/12/2026 |
| Security awareness platform | Per user / year | 120 | 115 | 5 | 15/03/2027 | 14/01/2027 |
| Network cloud management licenses | Per device / 3 years | 25 | 25 | 0 | 01/03/2029 | 31/12/2028 |
| PDF editor | Per user / year | 5 | 4 | 1 | 10/05/2027 | 11/03/2027 |

---

## Rules
- **Reminders 60 days** before every renewal (calendar + register)
- **Monthly:** reclaim licenses from leavers; check "Free" vs need
- **Quarterly:** vendor review against the SLA, and update the rating
- **Never store license keys or passwords in this file.** Point to the password vault instead
- Keep signed contracts and NDAs in one access-controlled folder

---
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager · [LinkedIn](https://www.linkedin.com/in/m-abukwaik)
