# 🎫 TICKET-001 — Computer Running Very Slow

## Ticket Information

| Field | Details |
|-------|---------|
| **Ticket ID** | TICKET-001 |
| **Date Opened** | 2026-05-01 |
| **Date Resolved** | 2026-05-01 |
| **Priority** | Medium |
| **SLA Target** | 8 hours |
| **Time to Resolve** | 45 minutes |
| **Status** | ✅ Resolved |

---

## 👤 User Report

**User:** Sarah M. — Office Staff  
**Reported Issue:**  
> "My computer has been very slow for the past two days. Everything takes forever to open and it sometimes freezes."

---

## 🔍 Troubleshooting Steps

**Step 1 — Gather basic information**
- Asked the user when the problem started and if anything changed recently (new software, updates, etc.)
- User confirmed no new software was installed; issue started after a Windows update

**Step 2 — Check system performance**
- Opened Task Manager (Ctrl + Shift + Esc)
- Found CPU usage at 95% and RAM usage at 89%
- Identified multiple unnecessary startup programs running in the background

**Step 3 — Disable unnecessary startup programs**
- Opened Task Manager → Startup tab
- Disabled 6 programs that were set to launch on startup but not needed daily

**Step 4 — Check disk space**
- Opened File Explorer → This PC
- Found C: drive was 97% full (only 2GB free out of 120GB)
- Low disk space was causing the system to slow down significantly

**Step 5 — Free up disk space**
- Ran Disk Cleanup utility
- Deleted temporary files, browser cache, and Recycle Bin contents
- Freed up 14GB of disk space

**Step 6 — Check for malware**
- Ran a full antivirus scan — no threats found

**Step 7 — Restart and verify**
- Restarted the computer
- Confirmed with the user that performance improved significantly

---

## ✅ Resolution

The issue was caused by two factors:
1. Too many programs running at startup consuming RAM and CPU
2. Very low disk space slowing down the operating system

After disabling unnecessary startup programs and freeing up disk space, the computer returned to normal performance.

---

## 📝 Notes & Recommendations

- Advised the user to regularly empty the Recycle Bin and Downloads folder
- Recommended keeping at least 15–20% of disk space free at all times
- Suggested monthly Disk Cleanup as a good maintenance habit
