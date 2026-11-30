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

Screenshots documenting file share configuration, permissions and access validation will be added following evidence collection.

## Project Outcome

The lab demonstrates centralised departmental file sharing, automated resource allocation and group-based access management.

Positive and negative access tests are used to validate that departmental resources are protected against unauthorised access.
