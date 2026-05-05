# 🎫 TICKET-002 — Cannot Connect to Wi-Fi

## Ticket Information

| Field | Details |
|-------|---------|
| **Ticket ID** | TICKET-002 |
| **Date Opened** | 2026-05-02 |
| **Date Resolved** | 2026-05-02 |
| **Priority** | High |
| **SLA Target** | 4 hours |
| **Time to Resolve** | 30 minutes |
| **Status** | ✅ Resolved |

---

## 👤 User Report

**User:** Karim B. — Sales Team  
**Reported Issue:**  
> "I can't connect to the office Wi-Fi since this morning. It shows the network but says 'Can't connect to this network'."

---

## 🔍 Troubleshooting Steps

**Step 1 — Confirm the issue**
- Asked if other devices are connecting to the same Wi-Fi — confirmed yes, only his laptop has the issue
- This tells us the problem is with the device, not the router

**Step 2 — Try basic fixes first**
- Asked user to turn Wi-Fi off and on again — issue persisted
- Restarted the laptop — issue persisted

**Step 3 — Forget and reconnect to the network**
- Right-clicked the Wi-Fi network → "Forget"
- Reconnected and entered the password again
- Issue persisted — still showing "Can't connect to this network"

**Step 4 — Reset network settings via Command Prompt**
- Opened Command Prompt as Administrator
- Ran the following commands:
```
netsh winsock reset
netsh int ip reset
ipconfig /release
ipconfig /flushdns
ipconfig /renew
```
- Restarted the laptop after running these commands

**Step 5 — Update Wi-Fi driver**
- Opened Device Manager → Network Adapters
- Found the Wi-Fi adapter had an outdated driver
- Right-clicked → "Update driver" → "Search automatically"
- Driver updated successfully

**Step 6 — Test connection**
- Reconnected to office Wi-Fi — connected successfully
- Tested browsing and email — both working normally

---

## ✅ Resolution

The issue was caused by a corrupted network configuration and an outdated Wi-Fi driver. Resetting the network stack via Command Prompt and updating the Wi-Fi driver resolved the problem.

---

## 📝 Notes & Recommendations

- Advised the user to keep Windows and drivers updated regularly
- Noted that network resets are a reliable fix for "Can't connect to this network" errors
- No hardware issues found — device is in good condition
