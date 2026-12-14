# Security and Auditing

## Overview

This section documents the implementation, administration and validation of security controls within the REXTECH Enterprise Infrastructure Lab.

Security policies were configured to strengthen domain authentication, reduce password-related security risks and enable monitoring of account management and authentication events.

A simulated account lockout incident was investigated and resolved to demonstrate practical security troubleshooting, incident management and account recovery.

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

The following investigation activities were performed:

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

### Post-Resolution Validation

The affected user successfully authenticated on CLIENT01.

The authenticated domain identity and workstation hostname were verified.

A subsequent investigation identified an issue with departmental network drive mappings.

## Security Event Monitoring

| Event ID | Description |
|---|---|
| 4740 | A user account was locked out |
| 4767 | A user account was unlocked |

These events provided an audit trail supporting incident investigation and resolution.

---

## Technical Evidence

### 01 – Baseline Password Policy

Initial domain password policy configuration before security hardening.

![Baseline Password Policy](01-password-policy-before.png)

### 02 – Hardened Password Policy

Verification of strengthened password requirements and account lockout settings following Group Policy refresh.

![Hardened Password Policy](02-password-policy-after.png)

### 03 – Account Lockout Policy

Configuration of account lockout threshold, duration and counter reset settings through Group Policy Management.

![Account Lockout Policy](03-account-lockout-policy.png)

### 04 – Advanced Audit Policy

Verification of selected authentication and account management audit settings.

![Advanced Audit Policy](04-advanced-audit-policy.png)

### 05 – Account Lockout Event

Windows Security Event ID 4740 identifying the affected domain user and originating workstation.

![Account Lockout Event 4740](05-account-lockout-event-4740.png)

### 06 – Account Lockout Verification

PowerShell verification of the affected user's account lockout status and failed password attempt count.

![Account Lockout Verification](06-account-lockout-verification.png)

### 07 – Administrative Account Recovery

Account unlock performed through Active Directory Users and Computers.

![Active Directory Account Unlock](07-active-directory-account-unlock.png)

### 08 – Account Unlock Verification

PowerShell verification confirming that the affected account was no longer locked.

![Account Unlock Verification](08-account-unlock-verification.png)

### 09 – Account Unlock Audit Event

Windows Security Event ID 4767 confirming the administrative account unlock operation.

![Account Unlock Event 4767](09-account-unlock-event-4767.png)

### 10 – User Recovery Validation

Successful domain authentication, Group Policy refresh and workstation identity verification on CLIENT01.

![User Recovery Validation](10-user-recovery-validation.png)

---

## Post-Recovery Incident Investigation

Following successful administrative account recovery, the affected user regained access to CLIENT01.

However, departmental network drives were no longer mapped.

### Incident Details

| Component | Details |
|---|---|
| Affected User | REXTECH\jcarter |
| Workstation | CLIENT01 |
| Domain Controller | DC01 |
| Affected Resources | IT and Webserver network drives |
| Incident Type | Group Policy drive mapping failure |

### Troubleshooting Activities

- Verified successful domain authentication using whoami.
- Confirmed workstation identity using hostname.
- Executed computer and user Group Policy refresh.
- Used net use to identify missing network drive mappings.
- Verified Active Directory security group membership.
- Confirmed membership of GG-IT-Users.
- Investigated applied Group Policies using gpresult.
- Confirmed successful DNS resolution.
- Verified TCP connectivity to DC01 over SMB port 445.

### Network Connectivity Results

| Component | Result |
|---|---|
| Domain Controller IP | 192.168.10.10 |
| Client IP | 192.168.10.20 |
| Destination Port | TCP 445 |
| TCP Connectivity | Successful |

### Preliminary Findings

Group Policy Results confirmed that no user Group Policy Objects were applied during the affected session.

The expected GPO-Users-Drive-Mapping policy was absent from the applied policy list.

Security group membership, DNS resolution and TCP connectivity to the SMB service on port 445 were successfully verified. Direct access to the affected network shares requires further validation.

The missing applied user Group Policy was identified as the likely explanation for the absent network drive mappings. The underlying reason for the policy not being applied requires further investigation.

### Incident Status

| Component | Status |
|---|---|
| Account Unlock | Successful |
| Domain Authentication | Successful |
| Workstation Access | Restored |
| Security Group Membership | Verified |
| DNS Resolution | Successful |
| SMB Connectivity | Successful |
| Group Policy Drive Mapping | Under Investigation |
| Direct File Share Access | Pending Validation |

### Infrastructure Limitation

Further troubleshooting was temporarily suspended due to insufficient physical host storage capacity.

Additional storage capacity is planned to support continued virtual infrastructure testing and future lab expansion.

---

## Administrative Commands

```powershell
Get-ADDefaultDomainPasswordPolicy | Format-List

gpupdate /force

auditpol /get /category:*

auditpol /get /subcategory:"Credential Validation"

auditpol /get /subcategory:"User Account Management"

auditpol /get /subcategory:"Kerberos Authentication Service"

Get-ADUser jcarter -Properties LockedOut,BadPwdCount |
Select-Object Name,SamAccountName,LockedOut,BadPwdCount

whoami

whoami /groups

hostname

net use

gpresult /r /scope user

Test-NetConnection DC01.rextech.local -Port 445
```

## Security Outcomes

- Strengthened domain password requirements.
- Implemented account lockout protection.
- Enabled advanced authentication auditing.
- Improved visibility into account management events.
- Investigated a simulated authentication incident.
- Successfully performed administrative account recovery.
- Restored domain authentication and workstation access.
- Investigated a subsequent Group Policy drive mapping incident.
- Documented outstanding issues and infrastructure limitations.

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
- Group Policy Troubleshooting
- DNS and SMB Connectivity Testing
- Structured Fault Isolation
- Technical Incident Documentation
- Infrastructure Resource Management

## Production Considerations

This implementation was performed in a controlled virtual lab environment.

A production deployment should additionally consider:

- Multifactor authentication where supported.
- Compromised-password screening.
- Centralised security log collection.
- Security Information and Event Management (SIEM).
- Automated security alerting.
- Privileged account management.
- Organisation-specific security requirements.
- Infrastructure capacity monitoring.
- Formal incident management procedures.

---

[Return to Project Overview](../../README.md)
