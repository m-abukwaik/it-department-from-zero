# Template 01 · IT Asset Register

Track every IT device from purchase to disposal. Copy the table into Excel / SharePoint / Lists, or keep it as a CSV.

## Columns
| Column | Description | Example |
|---|---|---|
| Asset ID | Unique ID, matches the sticker on the device | `HQ-LT-021` |
| Type | Laptop, Desktop, Monitor, Printer, Switch, AP, Router, Phone, UPS, Camera | `Laptop` |
| Brand / Model | Manufacturer and model | `Lenovo ThinkPad E14` |
| Serial number | From the device label | `PF3XXXXX` |
| Site / Location | Where it is | `Head Office · Floor 2` |
| Assigned to | User or department (or "Shared") | `<User Name>` |
| Status | In use · In stock · Repair · Retired · Lost | `In use` |
| Purchase date | DD/MM/YYYY | `15/09/2024` |
| Supplier | Vendor name | `<Vendor A>` |
| Warranty end | DD/MM/YYYY | `14/09/2027` |
| Cost | Purchase price | `<amount>` |
| OS / Firmware | Version | `Windows 11 24H2` |
| Encrypted | Yes / No / N/A | `Yes` |
| Managed (Intune / Dashboard) | Yes / No | `Yes` |
| Handover form signed | Yes / No + date | `Yes · 20/09/2024` |
| Notes | Anything useful | `Spare charger issued` |

## Example rows
| Asset ID | Type | Brand / Model | Serial | Site | Assigned to | Status | Warranty end | Encrypted |
|---|---|---|---|---|---|---|---|---|
| HQ-LT-021 | Laptop | Lenovo ThinkPad E14 | PF3XXXXX | Head Office | `<User A>` | In use | 14/09/2027 | Yes |
| SITE-AP-004 | Access Point | `<Vendor> AP model` | Q2XX-XXXX | Site A · Office | Shared | In use | 01/03/2029 | N/A |
| HQ-SW-001 | Switch | `<Vendor> 24-port PoE` | XXXXXXXX | Head Office · Rack | Shared | In use | 01/03/2029 | N/A |
| STOCK-LT-003 | Laptop | Lenovo ThinkPad E14 | PF3YYYYY | IT Store | — | In stock | 14/09/2027 | Yes |

## CSV header (copy into a .csv file)
    AssetID,Type,BrandModel,Serial,Site,AssignedTo,Status,PurchaseDate,Supplier,WarrantyEnd,Cost,OSFirmware,Encrypted,Managed,HandoverSigned,Notes

## Rules
- Every device gets an **Asset ID sticker** before it's issued
- Update the register on **every change**: issue, return, repair, move, retire
- **Monthly:** check warranties ending in the next 90 days
- **Quarterly:** spot-check 10% of devices physically
- **Retired devices:** record the data-wipe date and disposal method

---
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager · [LinkedIn](https://www.linkedin.com/in/m-abukwaik)
