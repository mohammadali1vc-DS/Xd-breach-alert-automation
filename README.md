# XD Breach Alert Automation

Emails hub owners about shipments sitting **at** or **in transit to** a cross-dock (XD) that have missed their promise date, with **3 or more days** since the last scan. Follow-up emails go into the same thread as the earlier alert, and hubs that already responded are skipped.

## What it does

1. Loads the shipment export (`Book12.csv`).
2. Keeps shipments where **Remark** is `At XD` or `Intransit to XD` **and** `LSA > 2` (days since the last scan).
3. Groups them by the hub they are currently at (`Current Location`, falling back to `Delivery Hub`).
4. Skips hubs listed in the **responded log**.
5. Looks up each hub's contacts in the mapping file.
6. Sends **one email per hub** with a table of its shipments, grouped by ageing.
7. Records each sent shipment in a **sent log**, so the next run replies in the same thread.
8. Exports hubs with no contacts to an Excel file for you to fix.

```
Shipment CSV ─► Filter (XD + LSA>2) ─► Group by hub ─► Skip responded ─► Find contacts ─► Send / reply in thread ─► Update sent log
                                                                             └─► no contact? ─► unmapped_xd_pocs_to_fix.xlsx
```

## Email behavior

| Situation | Result |
| :--- | :--- |
| First alert for the shipments | New email, subject `Urgent: ... Breach Alert at <hub> (<n> Shipments) \| Immediate Action Required` |
| Any of the shipments was alerted before | **Reply** (`Re: ...`) in the same thread, matched by Tracking ID, with reminder wording |
| Mix of statuses | Subject and body say "At XD / Intransit to XD" |
| Only in-transit shipments | Subject and body say "Intransit to XD" |
| Only at-XD shipments | Subject says "LPD Breached Shipments" |

The ageing in the text uses the **lowest LSA** in the group. For example, "3 days last scan ageing" means every shipment is at least 3 days old.

### Recipients

| Field | Who |
| :--- | :--- |
| **TO** | First available address from HI, then AM, then GM |
| **CC** | Remaining HI/AM/GM addresses, the global CC, and the zone POCs (East / North / West / South) |

## Requirements

- Python 3.10+, Jupyter
- `pip install pandas openpyxl`

## Files needed

| File | Purpose |
| :--- | :--- |
| `Book12.csv` | Shipment export. Needs `Tracking Id`, `Remark`, `LSA`, `Current Location`, `Delivery Hub`, `Delivery Pincode`, `Logistics Promise Date`. |
| `HI AM GM Email Id Latest_updated.xlsx` | Hub contacts. Needs `Hub Name`, `Zone`, `HI ~ EMAIL ID`, `AM EMAIL ID`, `GM MAIL ID`. |
| `responded_log.csv` or `.xlsx` | Optional. A hub column (`Hub Name`, `Delivery Hub`, `Current Location` or `Hub`) listing hubs that replied. These hubs are skipped. |
| `intransit_xd_sent_log.csv` | Created automatically. Used for threading. |

`Remark` (`At XD` / `Intransit to XD`), `LSA` and `Priority` are columns the shipment export must already contain. Add them before running if your raw export doesn't have them.

## Configuration

| Setting | Meaning |
| :--- | :--- |
| `DRY_RUN` | `True` prints what would be sent. `False` sends real emails. |
| `TEST_MODE_SEND_TO_SELF` | `True` sends everything only to `MY_TEST_EMAIL` |
| `LSA > 2` | Minimum ageing in days |
| `GLOBAL_CC`, `ZONE_CC_MAP` | Fixed CC addresses |

### Credentials

Set environment variables instead of hardcoding:

```bash
setx REPORT_SENDER "you@example.com"
setx REPORT_APP_PASSWORD "your-app-password"
```

## Usage

1. Put the shipment CSV, mapping file and (optional) responded log in the folder.
2. Run the notebook with `DRY_RUN = True` and check recipients and subjects.
3. Optionally set `TEST_MODE_SEND_TO_SELF = True` for a live test to yourself.
4. Set `DRY_RUN = False` and run again to send.

## Output

| File | Contents |
| :--- | :--- |
| `intransit_xd_sent_log.csv` | Tracking Id, Hub, Subject, Message-ID, Sent_At for every sent shipment |
| `unmapped_xd_pocs_to_fix.xlsx` | Hubs with no HI/AM/GM contact, with their pending count and Tracking IDs |

### Sample run

```
Total Unique Eligible Shipments: 85
✅ Alert sent for Hub 'CentralHub_FPT' (7 TIDs)
⚠️ No HI, AM, or GM emails found for hub 'CentralHub_L_MUMSF2'. Skipping 15 TIDs.
💾 Saved 24 new Tracking IDs to intransit_xd_sent_log.csv
🚨 Exported 16 unmapped facilities to 'unmapped_xd_pocs_to_fix.xlsx'
```

## Troubleshooting

| Problem | Fix |
| :--- | :--- |
| Many hubs skipped as "No HI, AM, or GM emails" | Add them to the mapping file. Hub names must match `Current Location`, ignoring case. Use `unmapped_xd_pocs_to_fix.xlsx` as the to-do list. |
| `SMTP Connection Failed` | Wrong app password, or SMTP is blocked on your network |
| Reply didn't thread | Those Tracking IDs aren't in the sent log, or the log was deleted |
| Hub keeps getting emails after replying | Add its name to the responded log, matching `Current Location` |
| Invalid address error | Check the mapping file for typos such as spaces inside an address |
| `KeyError` on a column | The export format changed. Check the column names. |

## Notes

- Threading is matched by **Tracking ID**. If any shipment in a hub's group was emailed before, the whole email goes out as a reply to the latest earlier message.
- A hub is skipped only if it's in the responded log. Shipments that stay pending after a reply are not chased, so update the log.
- Don't delete `intransit_xd_sent_log.csv`. Without it, every run sends fresh, unthreaded emails.
- Add `*.csv`, `*.xlsx` and `.ipynb_checkpoints/` to `.gitignore`. The files contain internal email addresses and shipment IDs.
