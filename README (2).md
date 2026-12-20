# Windows Help Desk Lab — Active Directory, DNS, DHCP, Group Policy & GLPI Ticketing

A self-built, on-premises Windows domain environment used to practice real Tier 1 / Tier 2 help desk work end to end: standing up the infrastructure, then logging, troubleshooting, resolving, and documenting **10 realistic support tickets** in a live ticketing system.

Everything was built from scratch using free and evaluation software in VirtualBox.

---

## What this project demonstrates

- Building and administering an **Active Directory** domain (users, groups, OUs)
- Configuring **DNS** and **DHCP** on Windows Server, including scope management
- Applying **Group Policy** (drive mapping, account policies)
- Managing **shared folders** with group-based NTFS/share permissions
- Standing up a **Linux server** (Ubuntu) and deploying the **GLPI** ticketing platform
- Working the **full help desk ticket lifecycle**: create → diagnose → fix → verify → document → close
- Troubleshooting the problems a Tier 1 tech actually sees every day

---

## Lab environment

| Machine | OS | Role | Notes |
|---|---|---|---|
| **DC1** | Windows Server 2025 (Eval) | Domain Controller — AD DS, DNS, DHCP | Static IP, domain `mortylab.local` |
| **CLIENT1** | Windows 11 Enterprise (Eval) | Domain-joined workstation | Gets IP via DHCP |
| **GLPI server** | Ubuntu Server | GLPI ticketing (LAMP stack) | Reachable at `glpi.mortylab.local` |

- **Domain:** `mortylab.local`
- **Client subnet:** `10.10.10.0/24`, gateway `10.10.10.1`
- **Virtualization:** Oracle VirtualBox (NAT Network for internal connectivity)

> Note: adjust IP addresses in this README to match your own build if they differ.

---

## Infrastructure setup (summary)

1. **Domain Controller** — installed AD DS on DC1 and promoted it to a domain controller for a new forest, `mortylab.local`.
2. **DNS** — configured forward lookup and external forwarders (8.8.8.8 / 1.1.1.1) so domain clients resolve both internal and internet names.
3. **DHCP** — authorized DHCP in AD and created an active scope on the `10.10.10.0/24` network to lease addresses to clients.
4. **Organizational Units** — created OUs for **HR, Sales, IT,** and **Disabled Users** to mirror a real company structure.
5. **Users & Groups** — created staff accounts and security groups (`GRP-HR`, `GRP-Sales`, `GRP-AllStaff`, etc.) to control resource access by department.
6. **Client join** — joined CLIENT1 (Windows 11) to the domain and confirmed domain logins.
7. **Group Policy** — applied policies including an automatic **S: drive mapping** to `\\DC1\Shared`.
8. **File shares** — created shared folders with permissions driven by security-group membership (most-restrictive-wins).
9. **GLPI** — installed Ubuntu Server, deployed the LAMP stack, and set up GLPI as the help desk ticketing system.

---

## Help desk tickets worked

All ten tickets were logged in GLPI, resolved against the live environment, verified, documented with a solution note, and closed.

| # | Ticket | Category | Resolution |
|---|---|---|---|
| 1 | Password reset request | Account | Reset password in AD with "must change at next logon"; verified login |
| 2 | Account locked out | Account | Unlocked account via ADUC → Account tab; advised updating saved passwords on other devices |
| 3 | New hire onboarding | Provisioning | Created user in Sales OU, added to `GRP-Sales` + `GRP-AllStaff`; verified login |
| 4 | Employee offboarding | Provisioning | Disabled account, removed from access groups, moved to Disabled Users OU (retained, not deleted) |
| 5 | Can't access shared folder | Permissions | User missing from department group; re-added to the group and verified share access |
| 6 | Department transfer (Sales → HR) | Permissions | Moved user to HR OU, removed `GRP-Sales`, added `GRP-HR`; verified new access |
| 7 | No internet / no network | DHCP | Client showed 169.254.x.x (APIPA); DHCP scope was deactivated — reactivated it, renewed the lease, valid IP restored |
| 8 | Password expired | Account | Explained 90-day expiry policy; walked user through Ctrl+Alt+Del → Change a password |
| 9 | Trust relationship failed | Domain | Reset the computer account and rejoined CLIENT1 to the domain; verified domain login |
| 10 | Mapped drive missing | Group Policy | Confirmed drive-map GPO linked to `\\DC1\Shared`; ran `gpupdate /force` + re-login; drive remapped |

---

## Key concepts (and why they matter)

- **APIPA (169.254.x.x)** — the "I couldn't reach a DHCP server" address. First thing to check on a no-internet call.
- **Account lockout vs. expiry** — a lockout is too many bad attempts (often a device still using an old saved password); an expiry is the password aging out under policy.
- **Security groups over individual permissions** — access is granted by group membership, not per-user, so onboarding/offboarding is fast and consistent.
- **Disable, don't delete** — offboarded accounts are disabled and retained so data and audit trails stay intact.
- **Domain trust / secure channel** — every domain computer shares a secret with the domain; when it falls out of sync, the fix is to rejoin the domain.

---

## Screenshots

> Passwords and credentials are intentionally kept out of this repo. This is a lab environment; none of the credentials are reused anywhere real.

### Ticket 1 — Password reset
![Password reset ticket solved in GLPI](screenshots/ticket01-glpi.png)
![Reset Password action in Active Directory](screenshots/ticket01-reset-menu.png)

### Ticket 2 — Account lockout
![Account lockout ticket solved in GLPI](screenshots/ticket02-glpi.png)
![Unlock option on the AD Account tab](screenshots/ticket02-unlock.png)

### Ticket 3 — New hire onboarding
![New hire ticket solved in GLPI](screenshots/ticket03-glpi.png)
![New user created in the Sales OU](screenshots/ticket03-newhire-aduc.png)

### Ticket 4 — Employee offboarding
![Offboarding ticket solved in GLPI](screenshots/ticket04-glpi.png)
![Disabled user moved to the Disabled Users OU](screenshots/ticket04-offboard-aduc.png)

### Ticket 5 — Shared-folder access
![Shared-folder access ticket solved in GLPI](screenshots/ticket05-glpi.png)
![Group membership restored (GRP-Sales)](screenshots/ticket05-memberof.png)

### Ticket 6 — Department transfer (Sales → HR)
![Department transfer ticket solved in GLPI](screenshots/ticket06-glpi.png)
![User moved to HR OU with GRP-HR](screenshots/ticket06-memberof.png)

### Ticket 7 — No internet (DHCP)
![No-internet ticket solved in GLPI](screenshots/ticket07-glpi.png)
![ipconfig showing 169.254 APIPA before the fix](screenshots/ticket07-dhcp-before.png)
![ipconfig showing a valid IP after the fix](screenshots/ticket07-dhcp-after.png)
![Reactivating the scope in the DHCP console](screenshots/ticket07-dhcp-console.png)

### Ticket 8 — Password expired
![Password-expiry ticket solved in GLPI](screenshots/ticket08-glpi.png)

### Ticket 9 — Trust relationship failed
![Trust-relationship ticket solved in GLPI](screenshots/ticket09-glpi.png)

### Ticket 10 — Mapped drive missing
![Mapped-drive ticket solved in GLPI](screenshots/ticket10-glpi.png)
![S: drive missing in File Explorer](screenshots/ticket10-drive-before.png)
![S: drive remapped after Group Policy refresh](screenshots/ticket10-drive-after.png)
![Running gpupdate on the client](screenshots/ticket10-gpupdate.png)

---

## Tools & technologies

`Windows Server 2025` · `Active Directory` · `DNS` · `DHCP` · `Group Policy` · `Windows 11` · `Ubuntu Server` · `GLPI` · `LAMP stack` · `VirtualBox` · `PowerShell / CMD`

---

## About

Built by **Mordecai (Morty) Mkundi** as a hands-on IT support / systems administration portfolio project, and as study toward CCNA and CompTIA certifications.

- GitHub: [MORTY-In-IT](https://github.com/MORTY-In-IT)
- LinkedIn: [mordecai-mkundi](https://www.linkedin.com/in/mordecai-mkundi)
