# Active Directory Administration

## Overview

This section documents the implementation and administration of Active Directory Domain Services within the REXTECH enterprise infrastructure lab.

## Environment

| Component | Configuration |
|---|---|
| Domain | rextech.local |
| Domain Controller | DC01 |
| Client Workstation | CLIENT01 |
| Virtualisation | Microsoft Hyper-V |

## Implementation

- Active Directory domain deployment.
- Domain workstation integration.
- Departmental organisational units.
- Domain user account provisioning.
- Security group administration.
- Centralised authentication.
- Group-based resource access.

## Departmental Structure

| Department | Test Account | Security Group |
|---|---|---|
| IT | jcarter | GG-IT-Users |
| HR | ejohnson | GG-HR-Users |
| Finance | dwilson | GG-Finance-Users |

## Technical Evidence

### 01 – Active Directory Organisational Units

Departmental organisational units configured to support centralised user administration and policy management.

![Active Directory Organisational Units](01-ad-organisational-units.png)

### 02 – Domain User Administration

Departmental user accounts provisioned within the Active Directory organisational structure.

![Domain User Administration](02-ad-domain-users.png)

### 03 – Security Group Membership

Group-based access management implemented using departmental Active Directory security groups.

![Security Group Membership](03-ad-security-group-membership.png)

### 04 – Domain-Joined Workstation

Windows 10 Pro workstation CLIENT01 integrated into the rextech.local domain.

![Domain Workstation](04-ad-domain-workstation.png)

### 05 – Domain Authentication and Resource Validation

Successful domain user authentication, Group Policy processing and departmental network drive mapping verified using PowerShell.

![Authentication Validation](05-ad-authentication-validation.png)

## Validation Results

| Test | Result |
|---|---|
| Active Directory domain deployment | PASS |
| Departmental OU configuration | PASS |
| Domain user provisioning | PASS |
| Security group membership | PASS |
| Workstation domain integration | PASS |
| Domain user authentication | PASS |
| Departmental resource mapping | PASS |

**Implementation Status:** Completed and validated.
## Outcome

Successfully implemented a centralised identity management environment supporting departmental resource allocation and role-based access controls.
