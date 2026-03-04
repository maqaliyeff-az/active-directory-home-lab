# 🖥️ Active Directory Home Lab

A self-built enterprise-style IT lab environment using VirtualBox and Windows Server 2019, designed to simulate real-world Active Directory infrastructure.

---

## 📌 Project Overview

This home lab was built to gain hands-on experience with Windows Server administration, Active Directory Domain Services, Group Policy management, and network permission structures — core skills required in IT support and cybersecurity roles.

---

## 🛠️ Tools & Technologies Used

| Tool | Purpose |
|------|---------|
| VirtualBox | Virtualization platform |
| Windows Server 2019 | Domain Controller |
| Windows 10/11 | Domain-joined client machines |
| Active Directory Domain Services (AD DS) | User and resource management |
| Group Policy Management Console (GPMC) | Policy enforcement |
| DNS Server | Name resolution within the domain |

---

## 🏗️ Lab Architecture

```
Domain: homelab.local
│
├── Domain Controller (Windows Server 2019)
│   ├── Active Directory Domain Services
│   ├── DNS Server
│   └── Group Policy Management
│
├── Client Machine 1 (Windows 10)
│   └── Domain-joined
│
└── Client Machine 2 (Windows 11)
    └── Domain-joined
```

---

## ✅ What I Built & Configured

### 1. Active Directory Domain Services
- Promoted Windows Server 2019 to Domain Controller
- Created and configured domain: `homelab.local`
- Set up DNS for internal name resolution

### 2. User & Group Management
- Created 20+ user accounts across different departments
- Organized users into Security Groups (IT, HR, Management)
- Applied role-based access control (RBAC) principles

### 3. Organizational Units (OUs)
- Structured OUs by department: IT, HR, Finance, Management
- Applied targeted Group Policies to specific OUs

### 4. Group Policy Objects (GPOs)
- **Password Policy** — minimum length, complexity requirements, expiry
- **Account Lockout Policy** — lockout after 5 failed attempts
- **Desktop Restrictions** — restricted Control Panel access for standard users
- **Login Banner** — deployed legal notice to all domain machines
- **Software Deployment** — configured automatic software push to client machines

### 5. NTFS & Share Permissions
- Created shared network folders with department-specific access
- Configured NTFS permissions separately from Share permissions
- Tested and resolved permission conflicts across multiple user roles

---

## 🔐 Security Concepts Applied

- **Principle of Least Privilege** — users only have access to what they need
- **Role-Based Access Control (RBAC)** — permissions assigned via groups, not individuals
- **Account Lockout Policies** — protection against brute-force attacks
- **Audit Logging** — enabled login success/failure event logging

---

## 📚 What I Learned

- How enterprise Active Directory environments are structured and managed
- The difference between local and domain accounts and when to use each
- How Group Policy is used to enforce security and manage configurations at scale
- The interaction between NTFS permissions and Share permissions
- Practical experience with DNS configuration in a Windows domain environment
- Real-world application of the Principle of Least Privilege

---

## 🚀 Next Steps

- [ ] Rebuild lab and add full screenshot documentation
- [ ] Add a second Domain Controller for redundancy
- [ ] Configure DHCP server role
- [ ] Set up basic intrusion detection with Windows Event Logs
- [ ] Integrate with Microsoft Azure AD (Hybrid setup)

---

## 👤 Author

**Mahammad Aliyev**  
IT Student — Computer Systems  
Riga Technical University  
📧 mahammad.aliyev771@gmail.com   

---

> *This lab was built for educational purposes as part of my journey into IT and cybersecurity.*
