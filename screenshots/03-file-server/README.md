# File Server and Access Management

## Overview

This section documents the implementation, administration and validation of centralised file services within the REXTECH enterprise infrastructure lab.

Departmental file shares were configured to support secure resource access, centralised data management and role-based access control using Active Directory security groups.

## Environment

| Component | Configuration |
|---|---|
| Domain | rextech.local |
| File Server | DC01 |
| Client Workstation | CLIENT01 |
| File Sharing Protocol | SMB |
| Identity Management | Active Directory |
| Access Management | Security Groups |
| File System | NTFS |
| Resource Allocation | Group Policy Preferences |

## Implementation

- Configured centralised SMB file shares.
- Established departmental resource separation.
- Implemented security group-based share permissions.
- Configured automated network drive allocation.
- Applied least-privilege access principles.
- Performed authorised and unauthorised access testing.
- Validated departmental resource isolation.

## Departmental File Shares

| Share | Drive | Authorised Security Group |
|---|---|---|
| IT | I: | GG-IT-Users |
| HR | H: | GG-HR-Users |
| Finance | F: | GG-Finance-Users |
| Webserver | W: | GG-IT-Users |

## Share Configuration

| Department | Network Path |
|---|---|
| IT | `\\DC01.rextech.local\IT` |
| HR | `\\DC01.rextech.local\HR` |
| Finance | `\\DC01.rextech.local\Finance` |
| Webserver | `\\DC01.rextech.local\Webserver` |

## Access Control Strategy

The access management strategy was designed around the principle of least privilege.

- Departmental security groups control resource allocation.
- Administrators retain administrative access.
- Users receive access appropriate to their departmental responsibilities.
- Unauthorised cross-departmental access is restricted.
- Group Policy automates network drive allocation.
- SMB and NTFS permissions provide access enforcement independently of drive mapping.

## Access Validation

| Test Scenario | Expected Result |
|---|---|
| IT user accessing IT share | Access granted |
| IT user accessing Webserver share | Access granted |
| HR user accessing HR share | Access granted |
| Finance user accessing Finance share | Access granted |
| HR user accessing Finance share | Access denied |
| Finance user accessing Webserver share | Access denied |

## PowerShell Validation

The following commands support identity, resource allocation and access validation:

```powershell
whoami
hostname
net use
Get-SmbShare
Get-SmbShareAccess -Name Finance
Get-ChildItem "\\DC01.rextech.local\Finance"
```

## Technical Skills Demonstrated

- Windows Server Administration
- SMB File Share Management
- Active Directory Security Groups
- NTFS Permissions
- Share Permissions
- Role-Based Access Control
- Least-Privilege Access Management
- PowerShell Administration
- Security Troubleshooting
- Access Control Validation
## Technical Evidence

### 01 – File Server Share Configuration

Centralised SMB shares configured on DC01 to provide departmental network resources.

![File Server Shares](01-file-server-shares.png)

### 02 – IT Share Permissions

Security group-based share permissions configured for authorised IT personnel.

![IT Share Permissions](02-it-share-permissions.png)

### 03 – HR Share Permissions

Departmental share permissions restricted to authorised HR security group members and administrators.

![HR Share Permissions](03-hr-share-permissions.png)

### 04 – Finance Share Permissions

Finance share permissions configured using Active Directory security groups to restrict access to departmental resources.

![Finance Share Permissions](04-finance-share-permissions.png)

### 05 – NTFS Security Permissions

Explicit NTFS permissions configured with inheritance disabled. Administrators and SYSTEM retain Full Control, while Finance users receive Modify permissions.

![NTFS Permissions](05-ntfs-permissions.png)

### 06 – Authorised Access Validation

Successful access to a departmental Finance document through the mapped network drive on CLIENT01.

![Authorised Access](06-file-server-authorised-access.png)

### 07 – Unauthorised Access Validation

Access to the restricted Webserver share was denied during testing from the Finance workstation session, demonstrating departmental access restrictions.

![Access Denied](07-file-server-access-denied.png)

---

[Return to Project Overview](../../README.md)

## Project Outcome

The lab demonstrates centralised departmental file sharing, automated resource allocation and group-based access management.

Positive and negative access tests are used to validate that departmental resources are protected against unauthorised access.
