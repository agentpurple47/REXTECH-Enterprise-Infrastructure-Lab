# Security and Auditing

## Overview

This section documents the implementation, administration and validation of security controls within the REXTECH Enterprise Infrastructure Lab.

Security policies were configured to strengthen domain authentication, reduce password-related security risks and enable monitoring of account management and authentication events.

A simulated account lockout incident was investigated and resolved to demonstrate practical security troubleshooting and incident management.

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

Repeated incorrect password attempts exceeded the configured account lockout threshold of 10 unsuccessful attempts.

The account lockout mechanism operated as intended.

### Resolution

The affected account was unlocked using Active Directory Users and Computers.

PowerShell was subsequently used to verify that the account was no longer locked.

Windows Security Event ID 4767 confirmed that the administrator had performed the account unlock operation.

### Post-Resolution Validation

The affected user successfully authenticated on CLIENT01.

The following checks were performed:

- Verified the authenticated domain identity.
- Confirmed the workstation hostname.
- Verified departmental network drive mappings.
- Confirmed restoration of normal user access.

## Security Event Monitoring

| Event ID | Description |
|---|---|
| 4740 | A user account was locked out |
| 4767 | A user account was unlocked |

These events provided an audit trail supporting incident investigation and resolution.

## Administrative Commands

```powershell
Get-ADDefaultDomainPasswordPolicy

gpupdate /force

auditpol /get /category:*

Get-ADUser -Identity jcarter -Properties LockedOut,BadPwdCount

whoami

hostname

net use
```

## Security Outcomes

- Strengthened domain password requirements.
- Implemented account lockout protection.
- Enabled advanced authentication auditing.
- Improved visibility into account management events.
- Investigated a simulated authentication incident.
- Restored user access through controlled account recovery.
- Validated service restoration following incident resolution.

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
- Post-Resolution Validation

## Production Considerations

This implementation was performed in a controlled virtual lab environment.

A production deployment should additionally consider compromised-password screening, multifactor authentication where supported, centralised security log collection, alerting and organisation-specific security requirements.


## Post-Recovery Incident Investigation

Following successful administrative account recovery, 
the affected user regained access to CLIENT01. 
However, departmental network drives were no longer mapped.

### Incident Description

- Affected user: REXTECH\jcarter
- Affected workstation: CLIENT01
- Domain controller: DC01
- Affected resources: IT and Webserver network drives
- Incident type: Group Policy drive mapping failure

### Successful Account Recovery

Domain authentication and workstation access were 
successfully restored. Both computer and user Group 
Policy refresh operations completed successfully.

![User Recovery](10-user-recovery-validation.png)

### Network Drive Mapping Investigation

The net use command confirmed that no network drives 
were mapped following account recovery.

![Drive Mapping Incident](11-drive-mapping-incident.png)

### Security Group Validation

The affected user retained membership of the 
GG-IT-Users Active Directory security group.

![Security Group Validation](12-security-group-validation.png)

### Group Policy Investigation

Group Policy Results confirmed that no user GPOs 
were applied. The expected GPO-Users-Drive-Mapping 
policy was absent from the applied policy list.

![Group Policy Investigation](13-gpo-troubleshooting.png)

### Network Connectivity Validation

DNS resolution and TCP connectivity to the domain 
controller over SMB port 445 were successful.

- Domain controller IP: 192.168.10.10
- Client IP: 192.168.10.20
- Destination port: 445
- TCP connectivity: Successful

![SMB Connectivity](14-smb-connectivity-validation.png)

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

### Preliminary Findings

The investigation identified a missing applied user 
Group Policy as the likely explanation for the absent 
network drive mappings.

The underlying reason for the policy not being applied 
requires further investigation.

Testing was temporarily suspended due to insufficient 
physical host storage capacity.

### Technical Skills Demonstrated

- Active Directory security administration
- Password policy hardening
- Account lockout management
- Windows security event investigation
- Incident response and recovery
- PowerShell diagnostics
- Group Policy troubleshooting
- DNS and SMB connectivity testing
- Structured fault isolation
- Technical incident documentation
- Infrastructure resource management


[Return to Project Overview](../../README.md)
