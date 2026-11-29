# Group Policy Administration

## Overview

This section documents the implementation, administration, troubleshooting and validation of Group Policy within the REXTECH enterprise infrastructure lab.

Group Policy was implemented to automate departmental network drive allocation and support role-based access management.

## Environment

| Component | Configuration |
|---|---|
| Domain | rextech.local |
| Domain Controller | DC01 |
| Client Workstation | CLIENT01 |
| Management Tool | Group Policy Management Console |
| GPO Name | GPO-Users-Drive-Mapping |
| Targeting Method | Security Group Item-Level Targeting |
| Drive Mapping Action | Replace |

## Implementation

- Created and configured a departmental drive mapping GPO.
- Implemented Group Policy Preferences.
- Configured security group-based item-level targeting.
- Automated departmental network drive allocation.
- Validated Group Policy processing on a domain-joined workstation.
- Investigated and resolved incorrect resource allocation.

## Departmental Drive Mapping

| Department | Drive | Network Path | Security Group |
|---|---|---|---|
| IT | I: | `\\DC01.rextech.local\IT` | GG-IT-Users |
| HR | H: | `\\DC01.rextech.local\HR` | GG-HR-Users |
| Finance | F: | `\\DC01.rextech.local\Finance` | GG-Finance-Users |
| Webserver | W: | `\\DC01.rextech.local\Webserver` | GG-IT-Users |

## Incident Investigation and Resolution

### Incident: Incorrect Network Drive Allocation

During Group Policy validation, an HR user incorrectly received the Webserver network drive.

### Root Cause

The Domain Users security group was included in the Webserver drive mapping item-level targeting configuration, resulting in unintended drive allocation.

### Resolution

1. Investigated the affected Group Policy configuration.
2. Reviewed the Webserver drive mapping preferences.
3. Identified incorrect security group targeting.
4. Removed the Domain Users targeting condition.
5. Configured the appropriate IT security group targeting.
6. Refreshed Group Policy on CLIENT01.
7. Verified departmental drive allocation.

### Outcome

The HR user received only the authorised departmental drive. IT users retained access to the IT and Webserver drives, while Finance users received only the Finance drive.

The incident demonstrated the importance of accurate policy targeting and least-privilege access management.

## PowerShell Validation

The following commands were used to validate user identity, Group Policy processing and network resource allocation:

```powershell
whoami
gpupdate /force
gpresult /r /scope user
net use
```

## Validation Results

| Test | Expected Result | Status |
|---|---|---|
| IT user authentication | Successful | PASS |
| IT drive mapping | I: and W: | PASS |
| HR user authentication | Successful | PASS |
| HR drive mapping | H: only | PASS |
| Finance user authentication | Successful | PASS |
| Finance drive mapping | F: only | PASS |
| Group Policy refresh | Successful | PASS |
| Incorrect drive allocation | Resolved | PASS |

## Technical Skills Demonstrated

- Group Policy Management
- Group Policy Preferences
- Active Directory Security Groups
- Item-Level Targeting
- Automated Resource Provisioning
- Role-Based Access Control
- PowerShell Administration
- Root Cause Analysis
- Technical Troubleshooting
- Least-Privilege Access Management
## Technical Evidence

### 01 – Group Policy Management

Group Policy Object linked to the REXTECH-Users organisational unit to support centralised user policy administration.

![Group Policy Management](01-gpo-management.png)

### 02 – Departmental Drive Mapping Configuration

Automated network drive allocation using Group Policy Preferences.

![Drive Mapping Configuration](02-gpo-drive-mappings.png)

### 03 – Security Group Item-Level Targeting

Security group-based targeting configured to restrict Webserver drive allocation to members of GG-IT-Users.

![Item-Level Targeting](03-gpo-item-level-targeting.png)

### 04 – IT Department Validation

Successful policy refresh and verification of the IT and Webserver network drives on CLIENT01.

![IT Department Validation](04-gpo-it-validation.png)

### 05 – HR Department Troubleshooting

#### Incident Identification

The HR user incorrectly received the Webserver drive mapping alongside the HR drive.

![HR Drive Mapping Error](05-gpo-hr-validation-error.png)

#### Root Cause Analysis

The Webserver drive mapping was incorrectly targeted at Domain Users instead of the GG-IT-Users security group.

#### Corrective Action

- Reviewed Group Policy Preferences.
- Identified incorrect item-level targeting.
- Replaced Domain Users with GG-IT-Users.
- Refreshed Group Policy on CLIENT01.
- Verified removal of the incorrect W: drive mapping.

![HR Drive Mapping Fix](05-gpo-hr-validation-fix.png)

#### Post-Remediation Validation

Confirmed that the HR user received only the authorised H: drive mapping and that the residual Webserver connection was no longer present.

![HR Final Validation](05-gpo-hr-validation.png)

### 06 – Finance Department Validation

Successful Group Policy refresh and verification that the Finance user received only the F: drive.

![Finance Department Validation](06-gpo-finance-validation.png)

## Final Validation Results

| Department | IT (I:) | HR (H:) | Finance (F:) | Webserver (W:) | Result |
|---|---|---|---|---|---|
| IT | Mapped | Not mapped | Not mapped | Mapped | PASS |
| HR | Not mapped | Mapped | Not mapped | Not mapped | PASS |
| Finance | Not mapped | Not mapped | Mapped | Not mapped | PASS |

All 12 departmental drive allocation checks passed following remediation.

## Project Outcome

Successfully implemented and validated automated departmental network drive allocation using Active Directory security groups and Group Policy Preferences.

The troubleshooting exercise demonstrated practical root cause analysis, policy remediation and post-incident validation.

Drive mapping controls resource presentation. Actual file access is enforced separately through SMB share and NTFS permissions.

## Implementation Status

Group Policy implementation and functional validation completed.

Technical evidence documentation in progress.
