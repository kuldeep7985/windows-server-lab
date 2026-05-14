# 🖥️ Windows Server Administration Lab

> Complete Windows Server 2019/2022 setup — Active Directory, Domain Controller, DHCP, DNS on VMware

![Windows Server](https://img.shields.io/badge/Windows_Server_2019%2F2022-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-607078?style=for-the-badge&logo=vmware&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-003399?style=for-the-badge&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

---

## 📋 Project Overview

Deployed and fully administered Windows Server 2019 and 2022 in a VMware Workstation virtual environment. Configured Active Directory Domain Services, promoted server to Domain Controller, managed domain users, set up DHCP for automatic IP assignment, configured DNS for name resolution, and performed server backup and restore operations.

---

## 🛠️ Tools & Environment

| Tool | Details |
|---|---|
| VMware Workstation | Virtualization platform |
| Windows Server 2019 | Primary server OS |
| Windows Server 2022 | Secondary server OS |
| Windows 10/11 Client | Domain-joined workstation for testing |

---

## 🏗️ Lab Architecture

```
┌─────────────────────────────────────────┐
│           VMware Workstation            │
│                                         │
│  ┌──────────────────┐  ┌─────────────┐  │
│  │  Windows Server  │  │  Windows 10 │  │
│  │  2019/2022       │  │  Client PC  │  │
│  │  - AD DS         │  │  (Domain    │  │
│  │  - DHCP Server   │  │   Member)   │  │
│  │  - DNS Server    │  │             │  │
│  │  - Domain Ctrl   │  │             │  │
│  └──────────────────┘  └─────────────┘  │
└─────────────────────────────────────────┘
```

---

## ⚙️ Step-by-Step Configuration

### Step 1 — Install Windows Server on VMware
- Created new VM in VMware Workstation
- Allocated: 2 CPU cores, 4GB RAM, 60GB storage
- Mounted Windows Server 2019 ISO
- Completed installation with Desktop Experience

### Step 2 — Configure Static IP on Server
```
IP Address    : 192.168.1.10
Subnet Mask   : 255.255.255.0
Default GW    : 192.168.1.1
DNS           : 127.0.0.1 (points to itself)
```

### Step 3 — Install Active Directory Domain Services
```
Server Manager → Add Roles and Features
→ Select: Active Directory Domain Services
→ Include management tools
→ Install
```

### Step 4 — Promote Server to Domain Controller
```
Post-install → Promote this server to Domain Controller
→ Add new forest
→ Root domain name: kuldeeplab.local
→ Set DSRM password
→ Complete promotion → Server reboots
```

### Step 5 — Create and Manage Domain Users
```
Active Directory Users and Computers (ADUC)
→ New → User
→ First name: Test | Last name: User01
→ Username: tuser01@kuldeeplab.local
→ Set password → Uncheck "must change at next logon"
→ Finish
```

### Step 6 — Join Client PC to Domain
```
Windows 10 Client:
System Properties → Computer Name → Change
→ Domain: kuldeeplab.local
→ Enter domain admin credentials
→ Restart client
```

### Step 7 — Configure DHCP Server
```
Server Manager → Add Roles → DHCP Server → Install

DHCP Manager → New Scope:
Scope Name    : LAN-SCOPE
IP Range      : 192.168.1.100 – 192.168.1.200
Subnet Mask   : 255.255.255.0
Default GW    : 192.168.1.1
DNS Server    : 192.168.1.10
Lease Duration: 8 days
→ Activate Scope
```

### Step 8 — Configure DNS Server
```
DNS Manager → Forward Lookup Zones
→ New Zone → Primary Zone
→ Zone name: kuldeeplab.local
→ Add Host (A) Record:
   Name: server01
   IP: 192.168.1.10
→ Test: nslookup server01.kuldeeplab.local
```

### Step 9 — Server Backup & Restore
```
Server Manager → Add Features → Windows Server Backup
→ Windows Server Backup → Backup Once
→ Full Server Backup → Local Drive
→ Schedule daily backups at 2:00 AM
```

---

## 🧪 Verification Commands

```powershell
# Check domain info
Get-ADDomain

# List all users in AD
Get-ADUser -Filter *

# Verify DHCP leases
Get-DhcpServerv4Lease -ScopeId 192.168.1.0

# Test DNS resolution
nslookup kuldeeplab.local
Resolve-DnsName server01.kuldeeplab.local

# Check domain join from client
whoami /fqdn
```

---

## ✅ Results Achieved

- ✔️ Windows Server 2019/2022 deployed on VMware
- ✔️ Active Directory configured — domain kuldeeplab.local created
- ✔️ Server promoted to Domain Controller successfully
- ✔️ Domain users created and managed in ADUC
- ✔️ Windows 10 client joined to domain — login with domain credentials
- ✔️ DHCP server distributing IPs automatically to clients
- ✔️ DNS resolving hostnames to IP addresses correctly
- ✔️ Server backup configured and tested

---

## 📚 Skills Demonstrated

`Windows Server 2019/2022` `Active Directory` `Domain Controller` `DHCP Server`
`DNS Server` `VMware Workstation` `Domain User Management` `Server Backup`
`PowerShell` `Windows Administration`

---

*Lab completed at Jetking Institute Faridabad — Jan–Apr 2026*
