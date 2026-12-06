# 02 · Identity and Email (Microsoft 365 / Entra ID)

One identity per person, used for email, files, Teams and devices, protected with MFA and controlled from one place.

## Goal
- Every user has **one** company account
- Professional email on `<your-domain>`
- MFA for everyone
- Clean **joiner / mover / leaver** process

---

## Step 1: Decide the platform
| Option | Fits when |
|---|---|
| **Microsoft 365 (cloud-only)** | New company, no on-premises servers. Simplest. |
| **Hybrid (on-prem AD + Entra ID)** | Existing Active Directory or legacy apps |
| **Join a group tenant** | Parent company / HQ already has Microsoft 365 |

> For a new department: **cloud-only** unless something forces hybrid.

## Step 2: Choose licenses
| Need | Typical license |
|---|---|
| Email, Teams, Office apps | Microsoft 365 Business Standard |
| + Intune, Defender, Conditional Access | Microsoft 365 Business Premium (≤ 300 users) / E3–E5 |
| Shared mailbox (info@, hr@) | No license needed |
| Field / frontline workers | F-licenses (lower cost) |

> **Business Premium** covers most security needs for small and medium companies in one license.

---

## Step 3: Set up the tenant
1. Create the tenant and add `<your-domain>` (DNS verification).
2. Set DNS records: **MX, SPF, DKIM, DMARC**. These protect your domain from spoofing.
3. Create **2 break-glass admin accounts** (long passwords, stored safely, excluded from MFA lockouts).
4. Use **separate admin accounts** for IT (e.g. `admin-<name>@`), not daily accounts.

## Step 4: Naming and structure
| Item | Standard (example) |
|---|---|
| User | `firstname.lastname@<your-domain>` |
| Shared mailbox | `hr@`, `it@`, `info@` |
| Groups | `GRP-<Department>`, e.g. `GRP-Finance` |
| Teams / SharePoint | One per department + company-wide |

Fill in **department, job title, manager and office** for every user. Approvals, reports and policies depend on it.

## Step 5: Security basics
- [ ] **MFA for all users** (Authenticator app)
- [ ] Block legacy authentication
- [ ] Conditional Access: block sign-ins from risky countries / unmanaged devices (Premium)
- [ ] Self-service password reset
- [ ] Admin roles: least privilege; no one is Global Admin by default

## Step 6: Migrate existing email (if any)
| From | Method |
|---|---|
| IMAP (cPanel, Roundcube, etc.) | Microsoft 365 IMAP migration |
| Google Workspace | Built-in Google migration |
| Another M365 tenant | Cross-tenant migration / third-party tool |

Plan: pilot users → batches → **MX cutover** (low-traffic time) → final sync → user support day.

---

## Step 7: Joiner / Mover / Leaver
| Event | Actions |
|---|---|
| **Joiner** | HR request → account + license + groups + MFA setup + device ready on day 1 |
| **Mover** | Update department / manager / groups; remove old access |
| **Leaver** | Block sign-in **same day**, convert mailbox to shared, transfer files, remove license, collect device |

> The leaver process protects company data. Make HR notify IT **before** the last day.

---

## Deliverables
- [ ] Tenant + domain + SPF / DKIM / DMARC
- [ ] Break-glass and separate admin accounts
- [ ] All users created with complete profiles
- [ ] MFA enforced
- [ ] Old email migrated
- [ ] Joiner / Mover / Leaver process agreed with HR

## Lessons from the field
- **Complete user profiles early.** Workflows like leave approvals depend on manager fields.
- **Train users on MFA in person.** It saves dozens of support calls.
- **Never let a manager's account be the only admin.** Ownership must stay with IT.

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
