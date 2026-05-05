# 🎫 TICKET-005 — Outlook Not Opening

## Ticket Information

| Field | Details |
|-------|---------|
| **Ticket ID** | TICKET-005 |
| **Date Opened** | 2026-05-05 |
| **Date Resolved** | 2026-05-05 |
| **Priority** | Medium |
| **SLA Target** | 8 hours |
| **Time to Resolve** | 25 minutes |
| **Status** | ✅ Resolved |

---

## 👤 User Report

**User:** Lina R. — HR Department  
**Reported Issue:**  
> "Outlook stopped working since yesterday. When I click it, it shows a loading screen then closes by itself. I have important emails I need to access."

---

## 🔍 Troubleshooting Steps

**Step 1 — Reproduce the issue**
- Remotely connected via TeamViewer
- Confirmed the issue: Outlook opens briefly, shows splash screen, then crashes silently

**Step 2 — Start Outlook in Safe Mode**
- Pressed Windows + R, typed: `outlook.exe /safe` and pressed Enter
- Outlook opened successfully in Safe Mode
- This tells us the problem is likely caused by a faulty add-in or a corrupted profile

**Step 3 — Disable add-ins**
- In Outlook Safe Mode: File → Options → Add-ins → Manage COM Add-ins → Go
- Found 2 add-ins enabled: one for Zoom and one for an old PDF tool
- Disabled both add-ins
- Restarted Outlook normally — still crashed

**Step 4 — Repair the Outlook profile**
- Opened Control Panel → Mail → Show Profiles
- Found the existing profile — clicked "Properties" → "Data Files"
- Ran the built-in inbox repair tool (SCANPST.EXE) on the .pst file
- Repair found and fixed errors in the data file

**Step 5 — Restart Outlook**
- Launched Outlook normally after the repair
- Outlook opened successfully with all emails intact

**Step 6 — Re-enable needed add-ins**
- Re-enabled only the Zoom add-in (which the user needs for meetings)
- Left the old PDF add-in disabled as it was outdated and unused

---

## ✅ Resolution

Outlook was crashing due to a corrupted .pst data file combined with a problematic add-in. Running the inbox repair tool (SCANPST) fixed the data file corruption, and disabling the outdated PDF add-in resolved the crash. The user regained full access to their emails with no data loss.

---

## 📝 Notes & Recommendations

- Advised the user to keep Microsoft Office updated to avoid known bugs
- Recommended removing unused add-ins to keep Outlook stable and fast
- No emails or data were lost during this incident
