
# Security and Auditing

## Overview

This section documents the implementation, administration and validation of security controls within the REXTECH Enterprise Infrastructure Lab.

Security policies were configured to strengthen domain authentication, reduce password-related security risks and enable monitoring of account management and authentication events.

A simulated account lockout incident was investigated and the affected account successfully recovered. A subsequent Group Policy drive mapping issue was investigated and documented.

## Environment

| Component | Configuration |
|---|---|
| Domain | rextech.local |
| Domain Controller | DC01 |
| Client Workstation | CLIENT01 |
| Directory Service | Active Directory Domain Services |
| Policy Management | Group Policy Management |
| Monitoring | Windows Event Viewer |
| Administration | PowerShell and ADUC |
| Virtualisation | Microsoft Hyper-V |

## Domain Password Policy

The default domain password policy was reviewed and strengthened to improve authentication security.

| Policy | Previous | Implemented |
|---|---|---|
| Minimum Password Length | 7 characters | 14 characters |
| Password Complexity | Enabled | Enabled |
| Maximum Password Age | 42 days | No periodic expiry |
| Minimum Password Age | 1 day | 1 day |
| Password History | 24 passwords | 24 passwords |
| Reversible Encryption | Disabled | Disabled |

The updated configuration promotes stronger passwords while avoiding unnecessary periodic password changes.

## Account Lockout Policy

Account lockout controls were implemented to reduce the risk of repeated password guessing.

| Policy | Configuration |
|---|---|
| Account Lockout Threshold | 10 failed attempts |
| Account Lockout Duration | 15 minutes |
| Reset Account Lockout Counter | 15 minutes |

The configuration was validated through a controlled authentication failure scenario.

## Advanced Audit Policy

Advanced security auditing was configured on the domain controller to improve visibility into authentication and account management activities.

| Audit Subcategory | Configuration |
|---|---|
| Credential Validation | Success and Failure |
| User Account Management | Success and Failure |
| Kerberos Authentication Service | Success and Failure |

The effective audit configuration was verified using the auditpol utility.

## Security Incident Investigation

### Incident Description

A controlled account lockout incident was simulated using the domain user James Carter (jcarter) on CLIENT01.

Repeated unsuccessful authentication attempts triggered the configured account lockout threshold.

### Investigation

1. Identified the affected domain user.
2. Reviewed Windows Security event logs on DC01.
3. Located Event ID 4740 confirming the account lockout.
4. Identified CLIENT01 as the originating workstation.
5. Verified the account lockout status using PowerShell.
6. Confirmed the failed password attempt count.

### Root Cause

Repeated incorrect password attempts reached the configured account lockout threshold of 10 unsuccessful attempts.

The account lockout mechanism operated as intended.

### Resolution

The affected account was unlocked using Active Directory Users and Computers.

PowerShell was subsequently used to verify that the account was no longer locked.

Windows Security Event ID 4767 confirmed that the administrator had performed the account unlock operation.

### Post-Recovery Validation

The affected user successfully authenticated on CLIENT01.

The following checks were performed:

- Verified the authenticated domain identity.
- Confirmed the workstation hostname.
- Successfully refreshed computer and user Group Policy.
- Verified Active Directory security group membership.
- Investigated missing departmental network drive mappings.

Account recovery was successful. Full network resource restoration remains pending.

## Security Event Monitoring

| Event ID | Description |
|---|---|
| 4740 | A user account was locked out |
| 4767 | A user account was unlocked |

These events provided an audit trail supporting incident investigation and account recovery.

## Post-Recovery Incident Investigation

### Incident Description

Following successful administrative account recovery, the affected user regained access to CLIENT01. However, departmental network drives were no longer mapped.

- Affected user: REXTECH\jcarter
- Affected workstation: CLIENT01
- Domain controller: DC01
- Affected resources: IT and Webserver network drives
- Incident type: Group Policy drive mapping failure

### Investigation and Fault Isolation

The following diagnostic activities were performed:

1. Verified domain authentication using whoami.
2. Confirmed the workstation identity using hostname.
3. Refreshed Group Policy using gpupdate /force.
4. Confirmed missing drive mappings using net use.
5. Verified security group membership using whoami /groups.
6. Investigated applied user policies using gpresult.
7. Validated DNS resolution and SMB connectivity using Test-NetConnection.

### Findings

The affected user retained membership of the GG-IT-Users Active Directory security group.

Group Policy Results confirmed that no user GPOs were applied. The expected GPO-Users-Drive-Mapping policy was absent from the applied policy list.

Network connectivity testing confirmed:

- Domain controller IP: 192.168.10.10
- Client IP: 192.168.10.20
- Destination port: TCP 445
- DNS resolution: Successful
- TCP connectivity: Successful

### Preliminary Root Cause

The absence of the expected applied user Group Policy was identified as the likely explanation for the missing network drive mappings.

The underlying reason for the policy not being applied requires further investigation.

Testing was temporarily suspended due to insufficient physical host storage capacity.

No causal relationship between the storage limitation and the Group Policy issue has been established.

### Incident Status

| Component | Status |
|---|---|
| Account unlock | Successful |
| Domain authentication | Successful |
| Workstation access | Restored |
| Security group membership | Verified |
| DNS resolution | Successful |
| SMB connectivity | Successful |
| Group Policy drive mapping | Under investigation |
| Direct file share access | Pending validation |

## Administrative Commands

```powershell
Get-ADDefaultDomainPasswordPolicy

gpupdate /force

auditpol /get /category:*

Get-ADUser -Identity jcarter -Properties LockedOut,BadPwdCount

whoami

hostname

net use

whoami /groups

gpresult /r /scope user

Test-NetConnection DC01.rextech.local -Port 445
```

## Security Outcomes

- Strengthened domain password requirements.
- Implemented account lockout protection.
- Enabled advanced authentication auditing.
- Improved visibility into account management events.
- Investigated a simulated authentication incident.
- Restored domain authentication through controlled account recovery.
- Identified a subsequent Group Policy issue through structured troubleshooting.
- Documented outstanding technical issues and infrastructure constraints.

## Technical Skills Demonstrated

- Active Directory Administration
- Group Policy Management
- Windows Server Security Hardening
- Password Policy Administration
- Account Lockout Management
- Advanced Audit Policy Configuration
- Windows Security Event Monitoring
- PowerShell Administration
- Authentication Troubleshooting
- Security Incident Investigation
- Root Cause Analysis
- Account Recovery
- Post-Recovery Validation
- DNS and SMB Connectivity Testing
- Structured Fault Isolation
- Infrastructure Resource Management
- Technical Documentation

## Technical Evidence

### 01 – Baseline Password Policy

Original domain password policy before security hardening.

![Baseline Password Policy](01-password-policy-baseline.png)

### 02 – Hardened Password Policy

Updated domain password requirements verified using PowerShell.

![Hardened Password Policy](02-password-policy-hardened.png)

### 03 – Account Lockout Policy

Configured account lockout threshold, duration and reset interval.

![Account Lockout Policy](03-account-lockout-policy.png)

### 04 – Baseline Audit Policy

Initial security auditing configuration before implementation.

![Baseline Audit Policy](04-audit-policy-baseline.png)

### 05 – Advanced Audit Policy

Successful implementation of selected authentication and account management audit settings.

![Advanced Audit Policy](05-audit-policy-enabled.png)

### 06 – Account Lockout Event

Windows Security Event ID 4740 identifying the affected user and originating workstation.

![Event ID 4740](06-event-4740-account-lockout.png)

### 07 – Account Lockout Validation

PowerShell verification of account lockout status and failed password attempt count.

![Account Lockout Validation](07-account-lockout-validation.png)

### 08 – Administrative Account Recovery

Account unlock performed through Active Directory Users and Computers.

![Account Unlock](08-ad-account-unlock.png)

### 09 – Account Unlock Event

Windows Security Event ID 4767 confirming the administrative account unlock operation.

![Event ID 4767](09-event-4767-account-unlock.png)

### 10 – User Recovery Validation

Successful workstation login, domain identity verification and Group Policy refresh.

![User Recovery Validation](10-user-recovery-validation.png)

### 11 – Drive Mapping Incident

PowerShell output confirming missing departmental network drive mappings.

![Drive Mapping Incident](11-drive-mapping-incident.png)

### 12 – Security Group Validation

Verification of the affected user's IT security group membership.

![Security Group Validation](12-security-group-validation.png)

### 13 – Group Policy Troubleshooting

Group Policy Results identifying the absence of applied user GPOs.

![Group Policy Troubleshooting](13-gpo-troubleshooting.png)

### 14 – SMB Connectivity Validation

Successful DNS resolution and TCP port 445 connectivity between CLIENT01 and DC01.

![SMB Connectivity Validation](14-smb-connectivity-validation.png)

## Production Considerations

This implementation was performed in a controlled virtual lab environment.

A production deployment should additionally consider:

- Compromised-password screening.
- Multifactor authentication where supported.
- Centralised security log collection.
- Automated security alerting.
- Privileged account management.
- Regular security policy reviews.
- Infrastructure capacity monitoring.
- Organisation-specific security requirements.

## Future Improvements

- Resolve the outstanding Group Policy drive mapping issue.
- Validate direct file share access.
- Confirm complete network resource restoration.
- Expand physical host storage capacity.
- Implement centralised security monitoring.

---

[Return to Project Overview](../../README.md)
