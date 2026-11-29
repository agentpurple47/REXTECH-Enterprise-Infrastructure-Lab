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

Screenshots documenting Group Policy configuration and client-side validation will be added to this section.

## Implementation Status

Group Policy implementation and functional validation completed.

Technical evidence documentation in progress.
