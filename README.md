# Active Directory Lab – Windows Server 2022

## Overview

This project simulates a real-world company environment using **Windows Server 2022**, **Active Directory Domain Services (AD DS)**, and **VMware Workstation**.

The lab demonstrates how a Windows domain is deployed and managed in a small business environment, including centralized user management, Group Policy, file sharing, security groups, and common IT Support administrative tasks.

---

## Project Objectives

- Deploy a Windows Active Directory domain
- Configure DNS for Active Directory
- Design an Organizational Unit (OU) structure
- Manage users and security groups
- Join Windows 11 client computers to the domain
- Apply Group Policy Objects (GPOs)
- Configure shared folders with secure permissions
- Simulate common Help Desk scenarios
- Practice troubleshooting within a Windows domain environment

---

## Lab Environment

| Component | Details |
|---|---|
| Hypervisor | VMware Workstation |
| Server OS | Windows Server 2022 |
| Client OS | Windows 11 Pro |
| Domain | `COMPANYLAB.local` |
| Domain Controller | `SRV-DC01` |
| Client Computers | `IT-PC01`, `HR-PC01`, `FIN-PC01` |

---

## Technologies Used

- VMware Workstation
- Windows Server 2022
- Windows 11 Pro
- Active Directory Domain Services (AD DS)
- DNS
- Organizational Units (OUs)
- Security Groups
- Group Policy Management
- NTFS Permissions
- Share Permissions
- SMB File Sharing

---

## Company Structure

```text
COMPANYLAB
├── IT
│   ├── Users
│   └── Computers
├── HR
│   ├── Users
│   └── Computers
├── Finance
│   ├── Users
│   └── Computers
├── Groups
├── Servers
└── Disabled Accounts
```

The Active Directory structure was designed to simulate a real company by separating departments, users, computers, security groups, servers, and disabled accounts.

---

## User Accounts

The following sample user accounts were created:

- Ahmed IT
- Sara HR
- Omar Finance

Each user was placed in the appropriate department OU and assigned to the correct security group.

---

## Security Groups

The following security groups were created:

- `IT_Admins`
- `HR_Users`
- `Finance_Users`

Security groups were used to simplify permission management and control access to department resources.

---

## Domain Join

Three Windows 11 client computers were successfully joined to the domain:

- `IT-PC01`
- `HR-PC01`
- `FIN-PC01`

The domain join process included:

- Renaming each computer
- Configuring DNS to point to the Domain Controller
- Joining the `COMPANYLAB.local` domain
- Logging in using Active Directory user accounts

---

## Group Policy

A Group Policy Object was created and linked to the **HR Organizational Unit**.

### Policy Applied

- Prevent access to Control Panel

The policy was tested and confirmed to affect HR users only.

---

## Shared Folders

The following department folders were created and shared over the network:

- HR
- Finance
- IT

The folders were shared using SMB and protected with NTFS and Share Permissions.

---

## Permissions

Access control was implemented using:

- NTFS Permissions
- Share Permissions

### Permission Examples

- HR users can access only the HR folder.
- Finance users can access only the Finance folder.
- IT administrators have broader administrative access.
- Unauthorized users are denied access to folders belonging to other departments.

---

## DNS Configuration

DNS was configured on the Domain Controller to support:

- Active Directory name resolution
- Domain discovery
- Client authentication
- Internal hostname resolution
- Client domain join

All client computers were configured to use the Domain Controller as their DNS server.

---

## Environment Validation

The environment was tested to verify:

- Successful domain join
- Successful Active Directory login
- Correct DNS functionality
- Correct Group Policy application
- Correct shared folder permissions
- Restricted access to unauthorized folders
- Correct user and computer identification

---

## Project Screenshots

### Part 1 – Infrastructure

#### 1. VMware Lab

This screenshot shows all virtual machines used in the lab:

- `SRV-DC01`

<img width="1366" height="768" alt="Server" src="https://github.com/user-attachments/assets/10f405a6-a317-4b95-9895-7d8449be2eb7" />

- `IT-PC01`

<img width="1366" height="768" alt="IT" src="https://github.com/user-attachments/assets/5a2624c8-cf79-4d0a-8aa9-53788553264d" />

- `HR-PC01`

<img width="1366" height="768" alt="HR" src="https://github.com/user-attachments/assets/0bac03a8-c53e-4c8b-ad98-5c1a690b1fb5" />

- `FIN-PC01`

<img width="1366" height="768" alt="FIN" src="https://github.com/user-attachments/assets/84e07a0f-211c-4c75-b941-e634f8e5aaa4" />

#### 2. Server Manager

This screenshot confirms that Active Directory Domain Services and DNS are installed.

<img width="1366" height="768" alt="home page" src="https://github.com/user-attachments/assets/0695e01a-f58f-45cb-82f6-9c4628c2f588" />

#### 3. Organizational Unit Structure

This screenshot shows the complete Active Directory OU structure.

<img width="677" height="563" alt="OUs" src="https://github.com/user-attachments/assets/9bf3cffc-67d1-45bc-bf8c-8a6304f12c77" />

#### 4. Active Directory Users

This screenshot shows the user accounts created for the company departments.

<img width="1366" height="768" alt="IT Users" src="https://github.com/user-attachments/assets/d3f7e332-14a6-47ad-9ed6-971d493510f1" />

<img width="1366" height="768" alt="HR Users" src="https://github.com/user-attachments/assets/7e7ca0de-222d-45c6-acf8-557216d4c904" />

<img width="1366" height="768" alt="FIN Users" src="https://github.com/user-attachments/assets/14944695-635a-44bd-9af5-fca08d9b19f9" />

#### 5. Security Groups

This screenshot shows the security groups created for IT, HR, and Finance.

<img width="673" height="768" alt="Groups" src="https://github.com/user-attachments/assets/ca1b065f-bd92-4fc7-bddf-3eff9e99bb8a" />

#### 6. Group Membership

This screenshot confirms that Sara HR is a member of the `HR_Users` security group.

<img width="682" height="666" alt="Mem HR2" src="https://github.com/user-attachments/assets/a229dd7d-cb43-456f-bf33-3a98a5f525eb" />

#### 7. Group Policy Management

This screenshot shows the Group Policy linked to the HR Organizational Unit.

<img width="1366" height="768" alt="block control panel HR" src="https://github.com/user-attachments/assets/ee0ba75a-5d63-432c-a1f6-595255891fe6" />

#### 8. Shared Folders

This screenshot shows the HR, Finance, and IT department shared folders.

<img width="1366" height="768" alt="HR advi" src="https://github.com/user-attachments/assets/9094fd90-eafa-4b98-97d6-0186e89e7f9c" />

<img width="1366" height="768" alt="FIN Advi " src="https://github.com/user-attachments/assets/e5997dfa-2eaf-4b7b-be9b-a60dd2f31b85" />

<img width="1366" height="768" alt="IT Advi" src="https://github.com/user-attachments/assets/53b731aa-b9b1-4a8d-867d-7be353f98b5d" />


#### 9. NTFS Permissions

This screenshot shows the NTFS permissions assigned to the `IT_Users` group.

<img width="1366" height="768" alt="IT Advi" src="https://github.com/user-attachments/assets/f9118655-be3e-4251-abc4-834741426b64" />

#### 10. DNS Manager

This screenshot shows the `companylab.local` Forward Lookup Zone.

<img width="1366" height="768" alt="DNS" src="https://github.com/user-attachments/assets/3d2bfc72-c7dc-4134-8050-8cbf8cde6c31" />


---

### Part 2 – Client Computers

#### IT-PC01

The IT client was successfully joined to the domain and logged in using the Ahmed IT account.

![IT Client Login](screenshots/clients/01-it-pc-login.png)

#### HR-PC01

The HR client was successfully joined to the domain and logged in using the Sara HR account.

![HR Client Login](screenshots/clients/02-hr-pc-login.png)

#### FIN-PC01

The Finance client was successfully joined to the domain and logged in using the Omar Finance account.

![Finance Client Login](screenshots/clients/03-fin-pc-login.png)

#### Command Verification

The following commands were used to verify the environment:

```cmd
whoami
hostname
gpresult /r
```

These commands confirm:

- The logged-in domain user
- The client computer name
- The Group Policies applied to the user and computer

![Command Verification](screenshots/clients/04-command-verification.png)

---

## Help Desk Scenarios

The following scenarios simulate common daily IT Support tasks in a Windows domain environment.

### Ticket 1 – Password Reset

#### Issue

The user forgot the account password and was unable to sign in.

#### Diagnosis

The account status was checked in Active Directory Users and Computers.

#### Resolution

- Reset the user's password.
- Enabled **User must change password at next logon**.

#### Result

The user successfully logged in using the temporary password and was prompted to create a new password.

#### Evidence

![Password Login Failure](screenshots/helpdesk/ticket-1/01-login-failure.png)

![Password Reset](screenshots/helpdesk/ticket-1/02-password-reset.png)

![Successful Login](screenshots/helpdesk/ticket-1/03-successful-login.png)

---

### Ticket 2 – Account Locked

#### Issue

The user's account became locked after multiple failed sign-in attempts.

#### Diagnosis

The user account properties were checked in Active Directory.

#### Resolution

The account was unlocked using Active Directory Users and Computers.

#### Result

The user successfully logged in again.

#### Evidence

![Account Locked](screenshots/helpdesk/ticket-2/01-account-locked.png)

![Unlock Account](screenshots/helpdesk/ticket-2/02-unlock-account.png)

![Successful Login](screenshots/helpdesk/ticket-2/03-successful-login.png)

---

### Ticket 3 – Shared Folder Access

#### Issue

A user received an **Access Denied** message when attempting to open a department shared folder.

#### Diagnosis

The user's security group membership and folder permissions were reviewed.

#### Resolution

The user was added to the correct department security group.

#### Result

The user successfully accessed the authorized shared folder while access to other department folders remained restricted.

#### Evidence

![Access Denied](screenshots/helpdesk/ticket-3/01-access-denied.png)

![Group Membership Updated](screenshots/helpdesk/ticket-3/02-group-membership-updated.png)

![Folder Access Successful](screenshots/helpdesk/ticket-3/03-folder-access-successful.png)

---

## Troubleshooting

The following challenges were encountered during the project:

### VMware Encryption Issue

Some Windows virtual machines had to be rebuilt after an issue involving VMware encryption.

### Domain Join Issues

The client DNS settings had to be configured correctly before the devices could locate and join the domain.

### NTFS and Share Permissions

Both permission layers had to be reviewed to ensure that users received the correct effective permissions.

### Network Discovery and SMB Shares

The difference between browsing devices through Network Discovery and directly accessing SMB shares was investigated and understood.

### Troubleshooting Approach

The issues were resolved by:

- Checking configuration settings
- Verifying DNS connectivity
- Reviewing user group membership
- Testing permissions using different domain accounts
- Repeating tests after each configuration change
- Confirming the final result from the client computers

---

## Skills Gained

- Windows Server Administration
- Active Directory Administration
- Domain Controller Deployment
- DNS Configuration
- Organizational Unit Design
- User and Group Management
- Security Group Management
- Group Policy Management
- NTFS Permissions
- Share Permissions
- SMB File Sharing
- Windows Domain Administration
- Help Desk Operations
- Account Troubleshooting
- Access Permission Troubleshooting
- Client Domain Integration

---

## Future Improvements

Future versions of this lab may include:

- DHCP Server
- Drive Mapping using Group Policy
- Folder Redirection
- Login Scripts
- Software Deployment through Group Policy
- Print Server
- Windows Server Backup
- WSUS
- Audit Policies
- Separate File Server
- Additional Help Desk ticket scenarios

---

## Conclusion

This project demonstrates the deployment and administration of a Windows Active Directory environment that simulates a small business infrastructure.

Through this lab, I gained practical experience in Windows Server administration, centralized user management, DNS, Group Policy, file sharing, access permissions, domain client management, and common Help Desk operations.

The project reflects practical skills relevant to **IT Support**, **Help Desk**, and **Junior System Administrator** roles and forms part of my professional IT portfolio.
