# 03 · Devices: Standard, Imaging, Intune and Encryption

Every company device is standard, managed, encrypted and ready on day one, and can be wiped remotely if lost.

## Goal
- One standard per device type
- Fast, repeatable setup
- Central management (policies, updates, apps)
- All laptops encrypted, with recovery keys stored centrally
- Full asset tracking

---

## Step 1: Define the standard
| Role | Device standard (example) |
|---|---|
| Office staff | Business laptop, i5 / Ryzen 5, 16 GB RAM, 512 GB SSD |
| Engineers / heavy users | i7 / Ryzen 7, 32 GB RAM, dedicated GPU if needed |
| Field / site | Rugged or business laptop + protective case |
| Shared / reception | Desktop or thin client |

> Choose **one or two models** from **one vendor** with on-site warranty (3 years). Spares and support become simple.

## Step 2: Naming and asset tagging
| Item | Standard (example) |
|---|---|
| Device name | `<SITE>-<TYPE>-<NUMBER>`, e.g. `HQ-LT-021` |
| Asset tag | Sticker with the same ID |
| Asset register | Serial, model, user, location, purchase date, warranty end |

## Step 3: Choose the setup method
| Method | Best for |
|---|---|
| **Windows Autopilot + Intune** | New devices: user signs in, everything installs automatically |
| **Imaging** (e.g. MDT / clone image) | Many identical devices, or slow internet at remote sites |
| Manual + checklist | Very small numbers only |

> At remote sites with weak internet, a **prepared image** on USB saves hours per device.

## Step 4: Manage with Intune
| Area | Policy |
|---|---|
| Enrollment | Entra ID join + auto-enroll in Intune |
| Compliance | Require encryption, updated OS, antivirus, password / PIN |
| Configuration | Wi-Fi profiles, VPN, browser settings, restrict USB storage (optional) |
| Updates | Windows Update rings: pilot group → everyone |
| Apps | Office, browser, PDF reader, VPN client, company apps |
| Mobiles | App protection policies (company data only in managed apps) |

## Step 5: Encryption
- **BitLocker on every laptop**, enforced by policy
- Recovery keys **backed up to Entra ID** automatically
- Test once: recover a key from the portal

> Before any disk or BIOS work, **confirm the recovery key exists**.

## Step 6: Device lifecycle
| Stage | Action |
|---|---|
| Purchase | Approved model only, registered on arrival |
| Deploy | Autopilot / image → user signs the handover form |
| Support | Remote support tool, warranty claims |
| Return / leaver | Collect, back up, wipe, reassign |
| Retire | Secure data wipe, certificate of disposal, remove from register |

---

## Deliverables
- [ ] Device standard approved
- [ ] Naming + asset tags + asset register
- [ ] Autopilot / image ready
- [ ] Intune compliance + configuration policies
- [ ] BitLocker on all laptops, keys in Entra ID
- [ ] Handover and return forms

## Lessons from the field
- **Check the disk partition layout** on new laptops. Small EFI partitions can break BIOS updates and cause BitLocker prompts. See the [EFI fix](https://github.com/m-abukwaik/windows11-efi-partition-fix).
- **Keep 1–2 spare laptops ready.** A broken laptop shouldn't stop someone working for days.
- **The handover form matters.** It makes users responsible and simplifies recovery.

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
