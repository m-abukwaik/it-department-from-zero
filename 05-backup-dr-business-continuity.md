# 05 · Backup, Disaster Recovery and Business Continuity

When something breaks (ransomware, deleted files, a dead server, a site outage), the business keeps running and data comes back.

## Key terms
| Term | Meaning | Example |
|---|---|---|
| **Backup** | Copy of data to restore later | Nightly backup of files |
| **RPO** | How much data you can afford to lose | 24 hours |
| **RTO** | How long until it works again | 4 hours |
| **DR** | Restoring IT after a disaster | Restore the server to new hardware |
| **BCP** | Keeping the **business** running meanwhile | Work from the cloud / another site |

---

## Step 1: Know what to protect
| Data / system | Where it lives | Owner | RPO | RTO |
|---|---|---|---|---|
| Email | Microsoft 365 | IT | 24 h | 4 h |
| Company files | OneDrive / SharePoint | Departments | 24 h | 4 h |
| Attendance / HR system | Local server | HR | 24 h | 8 h |
| CCTV recordings | NVR | Security | n/a (retention) | 24 h |
| Network configs | Firewall / switches | IT | After each change | 2 h |

## Step 2: The 3-2-1 rule
- **3** copies of data
- **2** different storage types
- **1** copy offsite / in the cloud, and ideally **immutable** (can't be changed by ransomware)

## Step 3: Backup by type
| What | Method |
|---|---|
| Microsoft 365 (mail, OneDrive, SharePoint, Teams) | A third-party M365 backup. Microsoft's recycle bin isn't a backup. |
| Servers / VMs | Image-level backup to NAS + cloud copy |
| User files | Move to OneDrive / SharePoint (synced + versioned) |
| Network devices | Automatic config backups (see [MikroTik Backup](https://github.com/m-abukwaik/mikrotik-playbook/blob/main/01-backup-and-restore.md)) |
| Critical apps / databases | Application-aware backups |

## Step 4: Test restores (non-negotiable)
| How often | Test |
|---|---|
| Monthly | Restore a random file / mailbox |
| Quarterly | Restore a full server to a test environment |
| Yearly | Full DR exercise with management |

> A backup that was never restored is only a hope.

---

## Step 5: Business continuity plan (BCP)
Keep it **short, printed and in the cloud**:
| Scenario | Plan |
|---|---|
| Internet down at a site | Automatic failover to the backup line |
| Office inaccessible | Staff work remotely (laptops + cloud + VPN) |
| Ransomware | Isolate, restore from clean backups, contact list |
| Server failure | Restore to spare hardware / cloud |
| Power outage | UPS → generator → graceful shutdown order |
| Key person unavailable | Documented procedures + shared admin vault |

### Emergency contacts sheet
- IT manager, management, ISPs, key vendors, insurance, security

---

## Deliverables
- [ ] Data / systems list with RPO and RTO
- [ ] 3-2-1 backups running
- [ ] Microsoft 365 backed up
- [ ] Restore tests scheduled and logged
- [ ] BCP document approved by management
- [ ] Emergency contact sheet

## Lessons from the field
- **Store backups somewhere ransomware can't reach.** Offline or immutable.
- **Document the restore steps,** not only the backup steps.
- **Involve management in one DR test.** They'll understand the value, and the budget.

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
