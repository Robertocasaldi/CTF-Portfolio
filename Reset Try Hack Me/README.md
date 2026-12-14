# 🏢 Reset - Active Directory Write-up (TryHackMe)

* **Platform:** TryHackMe
* **Category:** Active Directory / Windows
* **Key Techniques:** SMB RID Brute-Force, AS-REP Roasting, Constrained Delegation Abuse (S4U2Self + S4U2Proxy), ACL Abuse (`bloodyAD`), DCSync

---

## 📋 Executive Summary
Starting without valid domain credentials, I enumerated domain users via an SMB guest session using RID brute-forcing. After formatting the user list, I identified an account vulnerable to **AS-REP Roasting** and cracked its hash offline using **John the Ripper**. With valid domain credentials, I mapped the Active Directory environment with **BloodHound**, discovering an attack path leading to user **Darla Winters**, who had **Constrained Delegation** configured toward the target server. By abusing ACL permissions via `bloodyAD` to reset her password and performing an S4U2Self/S4U2Proxy delegation attack, I impersonated the Domain Administrator, extracted the `ntds.dit` database and registry hives (`SYSTEM` and `SAM`), and achieved full domain compromise.

---

## 🔍 1. Enumeration

### User Enumeration via SMB RID Brute-Force
Using a guest account session, I performed an SMB RID brute-force attack to extract the list of valid domain users:

![SMB RID Brute-Force User List](images/1.png)

Next, I cleaned and formatted the output to create a clean wordlist of usernames for further attacks:

![Cleaned User List](images/2.png)

---

## 🔑 2. Initial Access (AS-REP Roasting)

### Retrieving AS-REP Roastable Hash
Testing the extracted user list against the Key Distribution Center (KDC), I identified one account without Kerberos pre-authentication required and captured its TGT hash:

![AS-REP Roasting Hash](images/3.png)

### Offline Password Cracking
I cracked the captured hash offline using **John the Ripper** to obtain valid domain credentials:

![Cracking Hash with John the Ripper](images/4.png)

---

## 🩸 3. AD Enumeration & Privilege Escalation

### Identifying Constrained Delegation
Checking for Kerberoastable accounts yielded no results, but further enumeration revealed that the user **Darla Winters** had **Constrained Delegation** enabled:

![Darla Winters Constrained Delegation](images/5.png)

### BloodHound Attack Path Analysis
Inspecting **Darla Winters** in **BloodHound** confirmed that her account was allowed to delegate to our target server machine and showed an actionable privilege escalation chain:

![BloodHound Delegation Path](images/6.png)

### Password Reset via `bloodyAD`
Following the attack path identified in BloodHound, I activated my Python virtual environment (`venv`) and used **`bloodyAD`** to force a password reset on Darla Winters' account:

![BloodyAD Execution 1](images/7.png)

![BloodyAD Execution 2](images/8.png)

![BloodyAD Password Reset Confirmation](images/9.png)

---

## 👑 4. Domain Dominance (Constrained Delegation & DCSync)

### Impersonating Administrator (S4U2Self + S4U2Proxy)
With control over Darla Winters' account, I abused her Constrained Delegation privileges using `S4U2Self` and `S4U2Proxy` to impersonate the **Domain Administrator** and request a valid Service Ticket (TGS):

![Requesting TGS Ticket via S4U2](images/10.png)

I exported the generated ticket into the `KRB5CCNAME` environment variable to authenticate as Administrator:

![Exporting KRB5CCNAME](images/11.png)

### Dumping Domain Hashes & Remote Shell
Using the Kerberos ticket, I dumped the domain password hashes as Administrator:

![Dumping Domain Hashes](images/12.png)

Finally, I obtained a remote shell via `wmiexec` and extracted the registry hives (`SYSTEM` and `SAM`) alongside the Active Directory database (`ntds.dit`), achieving full domain compromise:

![Remote Shell and NTDS Extraction](images/13.png)

---

## 🛠️ 5. Remediation
* **Disable Anonymous/Guest SMB Access:** Restrict null and guest sessions on SMB shares to prevent unauthenticated RID brute-forcing and user enumeration.
* **Enforce Kerberos Pre-Authentication:** Ensure *"Do not require Kerberos preauthentication"* is disabled for all user accounts to mitigate AS-REP Roasting.
* **Audit Active Directory ACLs:** Apply the Principle of Least Privilege and remove unnecessary write/password-reset permissions over privileged accounts.
* **Restrict Constrained Delegation:** Limit delegation rights strictly to necessary service accounts and enable the *"Account is sensitive and cannot be delegated"* flag on high-privilege accounts like Domain Admins.
