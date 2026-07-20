# Active Directory Lab – Windows Server 2022

## Overview

This project simulates a real-world company environment using **Windows Server 2022**, **Active Directory Domain Services (AD DS)**, and **VMware Workstation**.

The lab demonstrates how to deploy and manage a Windows Domain, organize departments, manage users and computers, apply Group Policies, configure shared folders, and perform common IT Support tasks.

---

## Project Objectives

- Deploy an Active Directory Domain
- Configure DNS for domain services
- Organize departments using Organizational Units (OUs)
- Create and manage users and security groups
- Join Windows 11 client computers to the domain
- Apply Group Policy Objects (GPO)
- Configure shared folders with NTFS and Share Permissions
- Simulate common Help Desk administrative tasks
- Practice troubleshooting within a Windows Domain environment

---

# Lab Environment

| Component | Details |
|-----------|---------|
| Hypervisor | VMware Workstation |
| Server OS | Windows Server 2022 |
| Client OS | Windows 11 Pro |
| Domain | COMPANYLAB.local |
| Clients | 3 Windows 11 Computers |

---

# Technologies Used

- VMware Workstation
- Windows Server 2022
- Windows 11 Pro
- Active Directory Domain Services (AD DS)
- DNS
- Organizational Units (OU)
- Security Groups
- Group Policy Management (GPO)
- NTFS Permissions
- Share Permissions
- SMB File Sharing

---

# Company Structure

```
COMPANYLAB

├── IT
│   ├── Users
│   └── Computers
│
├── HR
│   ├── Users
│   └── Computers
│
├── Finance
│   ├── Users
│   └── Computers
│
├── Groups
├── Servers
└── Disabled Accounts
```

This structure simulates how many organizations organize their Active Directory environment by separating departments, users, computers, and administrative resources.

---

# User Accounts

Example users created during the project:

- Ahmed IT
- Sara HR
- Omar Finance

---

# Security Groups

- IT_Admins
- HR_Users
- Finance_Users

Each user was assigned to the appropriate security group according to their department.

---

# Domain Join

Three Windows 11 client machines were configured to join the Active Directory domain.

Steps included:

- Renaming each computer
- Configuring DNS to point to the Domain Controller
- Joining the domain
- Logging in using Active Directory accounts

---

# Group Policy

A Group Policy Object (GPO) was created and linked to the HR Organizational Unit.

Policy applied:

- Disable Control Panel access

The policy was verified to ensure it only affected HR users.

---

# Shared Folders

The following shared folders were created:

- HR
- Finance
- IT

Folders were shared over the network using SMB.

---

# Permissions

Two permission models were implemented:

- NTFS Permissions
- Share Permissions

Examples:

- HR users can access only the HR folder.
- Finance users can access only the Finance folder.
- IT administrators have broader administrative permissions.

---

# DNS

DNS was configured on the Domain Controller to support:

- Domain name resolution
- Active Directory authentication
- Client domain join

All client machines successfully resolved the domain through the internal DNS server.

---

# Testing

The environment was tested to verify:

- Successful domain join
- Successful Active Directory logon
- Correct DNS functionality
- Correct Group Policy application
- Correct shared folder permissions
- Restricted access to unauthorized folders

---

# Help Desk Scenarios

The following common IT Support tasks were performed:

### Password Reset

- Reset user password
- Force password change at next logon

### Unlock User Account

- Unlock locked accounts
- Restore user access

### Permission Verification

- Verify department folder access
- Confirm access restrictions for unauthorized users

---

# Troubleshooting

Challenges encountered during the project included:

- Rebuilding virtual machines after VMware encryption issues
- Understanding the domain join process
- Configuring NTFS and Share Permissions correctly
- Understanding the difference between Network Discovery and SMB Shared Folders

All issues were resolved through testing, troubleshooting, and configuration verification.

---

# Skills Gained

- Windows Server Administration
- Active Directory
- Domain Controller Deployment
- DNS Configuration
- Organizational Units
- User and Group Management
- Group Policy Management
- NTFS Permissions
- Share Permissions
- Windows Domain Administration
- Help Desk Operations
- Troubleshooting Windows Server Environments

---

# Project Screenshots

## VMware Lab

> *(Insert Screenshot)*

---

## Active Directory Users and Computers

> *(Insert Screenshot)*

---

## Organizational Units

> *(Insert Screenshot)*

---

## DNS Manager

> *(Insert Screenshot)*

---

## Group Policy Management

> *(Insert Screenshot)*

---

## Shared Folders

> *(Insert Screenshot)*

---

## Security Groups

> *(Insert Screenshot)*

---

## Windows 11 Domain Join

> *(Insert Screenshot)*

---

## User Login

> *(Insert Screenshot)*

---

## Folder Permissions Test

> *(Insert Screenshot)*

---

# Future Improvements

Possible future enhancements include:

- DHCP Server
- Folder Redirection
- Drive Mapping using GPO
- Login Scripts
- Software Deployment
- Print Server
- Windows Server Backup
- WSUS
- Audit Policies

---

# Conclusion

This project provided hands-on experience in deploying and managing a Windows Active Directory environment similar to those used in real organizations.

It strengthened my understanding of Windows Server administration, centralized user management, Group Policy, file permissions, DNS, and common IT Support operations.

The lab serves as a practical demonstration of foundational System Administration and Help Desk skills in an enterprise Windows environment.

---
