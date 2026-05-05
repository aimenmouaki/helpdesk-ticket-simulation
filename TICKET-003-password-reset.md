# 🎫 TICKET-003 — Forgot Windows Login Password

## Ticket Information

| Field | Details |
|-------|---------|
| **Ticket ID** | TICKET-003 |
| **Date Opened** | 2026-05-03 |
| **Date Resolved** | 2026-05-03 |
| **Priority** | High |
| **SLA Target** | 2 hours |
| **Time to Resolve** | 20 minutes |
| **Status** | ✅ Resolved |

---

## 👤 User Report

**User:** Nadia T. — Accounting  
**Reported Issue:**  
> "I can't log into my computer. I think I mistyped my password too many times and now I'm locked out."

---

## 🔍 Troubleshooting Steps

**Step 1 — Confirm account type**
- Asked if this is a personal Microsoft account or a local Windows account
- Confirmed it is a local Windows account (not connected to a domain or Microsoft account)

**Step 2 — Check if account is locked or password forgotten**
- User confirmed she simply forgot the password after being on leave for 2 weeks
- Account was not locked by policy — just a forgotten password

**Step 3 — Reset password via Administrator account**
- Logged into the hidden Administrator account by booting into Safe Mode
- Opened Computer Management → Local Users and Groups → Users
- Right-clicked the user's account → "Set Password"
- Set a temporary password and instructed user to change it immediately after login

**Step 4 — Verify access**
- User successfully logged in with the temporary password
- User was prompted and completed setting a new personal password

**Step 5 — Security reminder**
- Reminded the user never to share her new password
- Advised to use a password manager or a secure method to remember passwords

---

## ✅ Resolution

The user had forgotten her local Windows account password after returning from leave. The password was securely reset via the Administrator account in Safe Mode. The user regained access within 20 minutes.

---

## 📝 Notes & Recommendations

- Advised the user to set up a password hint (Windows supports this for local accounts)
- Suggested using a passphrase instead of a complex password — easier to remember, still secure
- Recommended the company consider a password reset policy to reduce future lockout tickets
