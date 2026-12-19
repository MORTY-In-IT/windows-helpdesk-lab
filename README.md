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

Screenshots are in the [`/screenshots`](./screenshots) folder.

| File | Shows |
|---|---|
| `ticket01-glpi.png` | Password reset ticket, logged and solved in GLPI |
| `ticket01-reset-menu.png` | Reset Password action in Active Directory |
| `ticket02-glpi.png` | Account lockout ticket (solved) |
| `ticket02-unlock.png` | Unlock option on the AD Account tab |
| `ticket03-glpi.png` | New hire onboarding ticket (solved) |
| `ticket03-newhire-aduc.png` | New user created in the Sales OU |
| `ticket04-glpi.png` | Offboarding ticket (solved) |
| `ticket04-offboard-aduc.png` | Disabled user moved to the Disabled Users OU |
| `ticket05-glpi.png` | Shared-folder access ticket (solved) |
| `ticket05-memberof.png` | Group membership restored (GRP-Sales) |
| `ticket06-glpi.png` | Department transfer ticket (solved) |
| `ticket06-memberof.png` | User moved to HR OU, group changed to GRP-HR |
| `ticket07-glpi.png` | No-internet / DHCP ticket (solved) |
| `ticket07-dhcp-before.png` | `ipconfig` showing 169.254 (APIPA, no DHCP) |
| `ticket07-dhcp-after.png` | `ipconfig` showing a valid IP after the fix |
| `ticket07-dhcp-console.png` | Reactivating the scope in the DHCP console |
| `ticket08-glpi.png` | Password-expiry ticket (solved) |
| `ticket09-glpi.png` | Trust-relationship ticket (solved) |
| `ticket10-glpi.png` | Mapped-drive ticket (solved) |
| `ticket10-drive-before.png` | S: drive missing in File Explorer |
| `ticket10-drive-after.png` | S: drive remapped after Group Policy refresh |
| `ticket10-gpupdate.png` | Running `gpupdate` on the client |

> Passwords and credentials are intentionally kept out of this repo. This is a lab environment; none of the credentials are reused anywhere real.

---

## Tools & technologies

`Windows Server 2025` · `Active Directory` · `DNS` · `DHCP` · `Group Policy` · `Windows 11` · `Ubuntu Server` · `GLPI` · `LAMP stack` · `VirtualBox` · `PowerShell / CMD`

---

## About

Built by **Mordecai (Morty) Mkundi** as a hands-on IT support / systems administration portfolio project, and as study toward CCNA and CompTIA certifications.

- GitHub: [MORTY-In-IT](https://github.com/MORTY-In-IT)
- LinkedIn: [mordecai-mkundi](https://www.linkedin.com/in/mordecai-mkundi)
