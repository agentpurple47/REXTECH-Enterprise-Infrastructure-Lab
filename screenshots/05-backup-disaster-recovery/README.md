# Module 05 – Backup and Disaster Recovery

## REXTECH Enterprise Infrastructure Lab

---

## Project Overview

This module demonstrates the implementation of a backup and disaster
recovery solution within a simulated enterprise Windows Server environment.

Windows Server Backup was deployed on the domain controller to protect
critical system components and departmental business data.

The implementation focuses on infrastructure resilience, data protection,
backup automation, access control and disaster recovery readiness.

---

## Objectives

- Deploy and configure Windows Server Backup.
- Provision dedicated backup storage.
- Protect Active Directory and critical system components.
- Perform and verify a System State backup.
- Configure automated backup scheduling.
- Include departmental file shares in the backup configuration.
- Prepare a controlled file-level recovery scenario.
- Validate NTFS and SMB permissions.
- Verify client-side access to departmental data.
- Document backup results and outstanding recovery tests.

---

## Infrastructure Environment

| Component | Configuration |
|---|---|
| Organisation | REXTECH |
| Active Directory Domain | rextech.local |
| Domain Controller | DC01 |
| Client Workstation | CLIENT01 |
| Virtualisation Platform | Microsoft Hyper-V |
| Server Platform | Windows Server |
| Client Platform | Windows 11 |
| Backup Solution | Windows Server Backup |
| Backup Storage | Dedicated Virtual Disk |
| Backup Volume | E: |
| Volume Label | REXTECH-Backup |
| Storage Capacity | Approximately 100 GB |
| File System | NTFS |

---

## Backup Architecture

```text
REXTECH Enterprise Infrastructure
              |
              |
       DC01 Domain Controller
              |
    +---------+----------+
    |                    |
Active Directory    Departmental Data
System State             |
                    +----+-----+------+-----------+
                    |          |      |           |
                  Finance      HR     IT       Webserver
                    |          |      |           |
                    +----------+------+-----------+
                               |
                     Windows Server Backup
                               |
                     REXTECH-Backup (E:)
                               |
                     Dedicated Virtual Disk
```

---

## Windows Server Backup Deployment

Windows Server Backup was assessed and installed on DC01 using
Windows Server administration tools and PowerShell.

The installation was verified before proceeding with storage
provisioning and backup configuration.

### Administrative Commands

```powershell
Get-WindowsFeature Windows-Server-Backup

Install-WindowsFeature Windows-Server-Backup

Get-WindowsFeature Windows-Server-Backup

wbadmin.msc

Get-Disk | Format-Table Number,FriendlyName,PartitionStyle,OperationalStatus,Size

Get-Volume | Format-Table DriveLetter,FileSystemLabel,FileSystem,SizeRemaining,Size
```

---

## Backup Storage Provisioning

A dedicated virtual disk was provisioned to separate backup data
from the primary operating system volume.

| Component | Configuration |
|---|---|
| Primary Disk | Approximately 60 GB |
| Additional Backup Disk | Approximately 100 GB |
| Backup Drive Letter | E: |
| Volume Label | REXTECH-Backup |
| File System | NTFS |
| Purpose | Backup storage |

Separating backup storage from the operating system volume reduces
dependency on the primary virtual disk.

However, both virtual disks remain within the lab infrastructure.
This does not provide independent offsite disaster recovery protection.

---

## System State Backup

A manual System State backup was performed using Windows Server Backup.

System State protection on a domain controller includes critical
components required for Active Directory recovery.

These include:

- Active Directory Domain Services database.
- SYSVOL.
- Windows Registry.
- Critical system configuration.
- Essential boot and protected system components.

### Backup Execution Results

| Component | Result |
|---|---|
| Backup Server | DC01 |
| Backup Method | Backup Once Wizard |
| Backup Type | System State |
| Destination | E: |
| Data Transferred | 12.14 GB |
| Backup Date | 28 November 2026 |
| Completion Time | 10:42 PM |
| Backup Status | Successful |

The successful backup was verified through Windows Server Backup
and the presence of the WindowsImageBackup directory.

---

## Automated Backup Configuration

An automated backup schedule was configured to improve
infrastructure resilience and reduce reliance on manual backups.

### Backup Scope

| Protected Resource | Purpose |
|---|---|
| System State | Active Directory and critical system protection |
| C:\Shares\Finance | Finance departmental data |
| C:\Shares\HR | Human Resources departmental data |
| C:\Shares\IT | IT departmental data |
| C:\Shares\Webserver | Webserver-related data |

### Backup Schedule

| Setting | Configuration |
|---|---|
| Backup Frequency | Daily |
| Scheduled Time | 11:00 PM |
| Next Scheduled Backup | 29 November 2026 |
| Backup Destination | Local backup volume |
| Schedule Configuration | Successful |
| Scheduled Execution | Pending verification |

The backup management console confirmed that a regular scheduled
backup had been configured.

Successful execution of a scheduled backup remains subject to
further validation.

---

## File-Level Recovery Test Preparation

A controlled recovery test document was created within the
Finance departmental file share.

The document represents simulated business-critical information
that can be used to validate file-level backup and restoration.

### Test Document Details

| Component | Configuration |
|---|---|
| File Name | Finance-Recovery-test.txt |
| Document ID | FIN-001 |
| Department | Finance |
| Classification | Internal |
| Local Path | C:\Shares\Finance |
| Network Path | \\DC01\Finance |
| Test Objective | File-level backup and recovery validation |

### Test Document Content

```text
REXTECH FINANCE DEPARTMENT
Backup and Disaster Recovery Test
Document ID: FIN-001
Classification: Internal
Purpose: Verify successful file-level backup and recovery.
```

The test document was successfully opened and its contents verified.

---

## NTFS Permission Validation

NTFS permissions were reviewed to ensure departmental data
remained protected by role-based access controls.

| Security Principal | Permission |
|---|---|
| REXTECH\GG-Finance-Users | Modify |
| REXTECH\Administrators | Full Control |
| SYSTEM | Full Control |

Permissions were inherited from the Finance departmental folder.

---

## SMB Share Permission Validation

Share permissions were reviewed to verify the network access
configuration for the Finance departmental share.

| Security Principal | Share Permission |
|---|---|
| REXTECH\Administrators | Full Control |
| REXTECH\GG-Finance-Users | Change |

Network share:

```text
\\DC01\Finance
```

The configuration demonstrates the use of both NTFS and SMB
permissions to implement departmental access control.

---

## Client-Side Validation

The Finance recovery test document was successfully opened
from CLIENT01.

This confirmed that the test document was readable from the
client workstation at the time of validation.

The available evidence confirms file accessibility but does not
independently establish that the document was restored from backup.

---

## Implementation Evidence

### 01 – Finance Recovery Test Document

Creation and content verification of the Finance departmental
recovery test document.

![Finance Recovery Test Document](01-finance-recovery-test-document.webp)

---

### 02 – Client-Side File Access

Successful opening of the Finance test document from CLIENT01.

![Client Recovery File Access](02-finance-recovery-test-client-access.webp)

---

### 03 – NTFS Permission Verification

Verification of inherited NTFS permissions and departmental
security group access.

![NTFS Permission Verification](03-recovery-ntfs-permissions.webp)

---

### 04 – SMB Share Permission Verification

Verification of network share permissions for the Finance department.

![SMB Share Permissions](04-recovery-smb-permissions.webp)

---

### 05 – Backup Storage Verification

Verification of the WindowsImageBackup directory on the
dedicated backup volume.

![Backup Storage Verification](05-backup-storage-verification.webp)

---

### 06 – Successful Manual Backup

Windows Server Backup console confirming successful
manual backup execution.

![Successful Manual Backup](06-successful-manual-backup.webp)

---

### 07 – Backup Schedule Wizard

Initial configuration of the automated backup schedule.

![Backup Schedule Wizard](07-backup-schedule-wizard.webp)

---

### 08 – Backup Scope Configuration

Selection of System State and departmental file shares
for scheduled backup protection.

![Backup Scope Configuration](08-backup-scope-configuration.webp)

---

### 09 – Backup Destination Selection

Configuration stage for selecting the backup destination volume.

![Backup Destination Selection](09-backup-destination-selection.webp)

---

### 10 – Automated Backup Schedule Verification

Confirmation that a regular scheduled backup was configured
with the next execution scheduled for 11:00 PM.

![Automated Backup Schedule](10-automated-backup-schedule-verification.webp)

---

### 11 – Backup Feature Preinstallation Assessment

PowerShell verification showing Windows Server Backup
was available before installation.

![Backup Feature Preinstallation](11-backup-feature-preinstallation.webp)

---

### 12 – Backup Feature Installation Verification

Successful Windows Server Backup installation and
PowerShell-based storage assessment.

![Backup Feature Installation](12-backup-feature-installation-verification.webp)

---

### 13 – System State Backup Completion

Successful completion of the System State backup,
with 12.14 GB transferred to the E: backup volume.

![System State Backup Completed](13-system-state-backup-completed.webp)

---

### 14 – Dedicated Backup Disk Provisioning

Additional 100 GB virtual disk provisioned for
dedicated backup storage.

![Backup Disk Provisioning](14-backup-disk-provisioning.webp)

---

### 15 – Finance Test Document Validation

Verification of the Finance recovery test document
and its original content.

![Finance Test Document Validation](15-finance-test-document-validation.webp)

---

## Backup and Recovery Validation Results

| Validation Activity | Status |
|---|---|
| Windows Server Backup Installation | Successful |
| PowerShell Feature Verification | Successful |
| Dedicated Backup Disk Provisioning | Successful |
| Backup Volume Configuration | Successful |
| Manual System State Backup | Successful |
| Backup Storage Verification | Successful |
| Automated Backup Scheduling | Configured |
| Departmental Backup Scope | Configured |
| Finance Test Document Creation | Successful |
| NTFS Permission Verification | Successful |
| SMB Permission Verification | Successful |
| Client-Side File Accessibility | Successful |
| Scheduled Backup Execution | Pending Verification |
| File-Level Restoration | Pending Verification |
| System State Restoration | Not Tested |
| Full Disaster Recovery Simulation | Not Tested |

---

## Recovery Point Objective (RPO)

Recovery Point Objective defines the maximum acceptable amount
of data loss measured in time.

With a daily backup schedule, the proposed recovery point
objective is approximately 24 hours, assuming scheduled
backups complete successfully.

| Component | Target |
|---|---|
| Backup Frequency | Daily |
| Proposed RPO | 24 Hours |
| RPO Validation | Pending |

---

## Recovery Time Objective (RTO)

Recovery Time Objective defines the acceptable duration
required to restore services following an incident.

A provisional recovery target has been identified for
future disaster recovery testing.

| Component | Target |
|---|---|
| File-Level Recovery | Within 1 Hour |
| Infrastructure Recovery | Within 4 Hours |
| RTO Validation | Pending |

These are proposed lab objectives rather than measured
recovery performance results.

---

## Infrastructure Limitations

The current implementation operates within a virtualised
enterprise home lab environment.

Identified limitations include:

- Limited physical host storage capacity.
- Backup storage located within the same lab infrastructure.
- No independent offsite backup copy.
- No immutable backup repository.
- Scheduled backup execution requires further verification.
- File-level restoration requires further validation.
- System State restoration has not been performed.
- Full infrastructure disaster recovery has not been tested.

These limitations are documented to distinguish the current
implementation from a production-ready disaster recovery solution.

---

## Future Improvements

- Verify successful automated backup execution.
- Perform a controlled file deletion and restoration test.
- Validate recovered file contents.
- Compare original and restored file hashes.
- Verify permissions following file restoration.
- Measure actual file recovery time.
- Test System State restoration in an isolated environment.
- Implement an independent external backup destination.
- Implement offsite or cloud-based backup protection.
- Introduce backup retention and monitoring policies.
- Adopt the 3-2-1 backup strategy.

---

## Administrative and Validation Commands

### Backup Feature Management

```powershell
Get-WindowsFeature Windows-Server-Backup

Install-WindowsFeature Windows-Server-Backup
```

### Storage Assessment

```powershell
Get-Disk

Get-Volume

Get-Partition
```

### Backup Management

```powershell
wbadmin.msc

wbadmin get versions

wbadmin get status

Get-WBSummary

Get-WBPolicy
```

### File and Permission Verification

```powershell
Get-SmbShare

Get-SmbShareAccess -Name Finance

Get-Acl "C:\Shares\Finance"

Get-ChildItem "C:\Shares\Finance"
```

### Proposed File Integrity Validation

```powershell
Get-FileHash "C:\Shares\Finance\Finance-Recovery-test.txt" -Algorithm SHA256
```

Additional backup and recovery validation commands are included
as references for future testing.

---

## Business Continuity Outcomes

- Established a dedicated backup storage configuration.
- Successfully protected critical domain controller System State.
- Implemented automated backup scheduling.
- Included departmental data in the scheduled backup scope.
- Established a controlled file recovery test scenario.
- Verified departmental NTFS and SMB access controls.
- Confirmed client-side file accessibility.
- Identified disaster recovery limitations.
- Defined proposed recovery objectives.
- Established a foundation for further recovery testing.

---

## Technical Skills Demonstrated

- Windows Server Administration
- Windows Server Backup
- Active Directory Backup Protection
- System State Backup
- Microsoft Hyper-V Administration
- Virtual Disk Provisioning
- Disk and Volume Management
- PowerShell Administration
- Automated Backup Scheduling
- Backup Monitoring and Verification
- NTFS Permission Management
- SMB Share Permission Management
- Role-Based Access Control
- Disaster Recovery Planning
- Business Continuity Planning
- Recovery Point Objective Planning
- Recovery Time Objective Planning
- Technical Infrastructure Documentation

---

## Project Status

**Backup Infrastructure Implementation: Completed**

**Manual System State Backup: Successful**

**Automated Backup Configuration: Completed**

**Disaster Recovery Validation: In Progress**

The backup infrastructure has been successfully implemented
and the initial System State backup verified.

Further recovery testing is required before the complete
disaster recovery lifecycle can be considered validated.

---

## Author

**Rexford Amoah**

IT Support and Infrastructure Professional

REXTECH Enterprise Infrastructure Lab

- GitHub: https://github.com/agentpurple47
- LinkedIn: https://www.linkedin.com/in/rexford-amoah-876b19110/

---

[Return to Main Project](../../README.md)
