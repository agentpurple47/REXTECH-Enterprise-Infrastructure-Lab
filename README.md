# REXTECH – Enterprise Infrastructure & Security Lab

![Windows Server](https://img.shields.io/badge/Windows%20Server-Infrastructure-0078D4)
![Active Directory](https://img.shields.io/badge/Active%20Directory-Identity%20Management-0078D4)
![Hyper-V](https://img.shields.io/badge/Hyper--V-Virtualisation-blue)
![PowerShell](https://img.shields.io/badge/PowerShell-Administration-5391FE)
![Backup](https://img.shields.io/badge/Backup%20%26%20Recovery-Tested-green)

## Project Overview

REXTECH is an independent enterprise IT infrastructure lab designed to demonstrate practical systems administration, infrastructure management, IT security, technical troubleshooting and disaster recovery capabilities.

The project simulates a small organisation with IT, HR and Finance departments, implementing centralised identity management, automated resource provisioning, departmental access controls, security monitoring and backup and recovery procedures.

## Project Objectives

- Deploy and administer a Windows Server domain environment.
- Implement centralised identity and access management.
- Automate departmental resource allocation using Group Policy.
- Configure secure file sharing and role-based access controls.
- Implement domain security hardening and security auditing.
- Investigate and resolve simulated technical incidents.
- Implement backup scheduling and validate file recovery.

## Infrastructure Architecture

```mermaid
graph TD
    HOST["Microsoft Hyper-V Host"]
    HOST --> DC["DC01 - Windows Server"]
    HOST --> CLIENT["CLIENT01 - Windows 10"]

    DC --> AD["Active Directory and DNS"]
    DC --> GPO["Group Policy"]
    DC --> FS["Departmental File Shares"]
    DC --> AUDIT["Security Auditing"]
    DC --> BACKUP["Windows Server Backup"]

    CLIENT -->|Domain Authentication| DC

    FS --> IT["IT - I Drive"]
    FS --> HR["HR - H Drive"]
    FS --> FIN["Finance - F Drive"]
    FS --> WEB["Webserver - W Drive"]

    BACKUP --> STORAGE["100 GiB Backup Disk - E Drive"]
```


## Environment Configuration

| Component | Configuration |
|---|---|
| Virtualisation | Microsoft Hyper-V |
| Domain | rextech.local |
| Domain Controller | DC01 |
| Client Workstation | CLIENT01 |
| Client OS | Windows 10 |
| Identity Management | Active Directory Domain Services |
| Resource Management | Group Policy |
| File Services | SMB and NTFS |
| Backup Solution | Windows Server Backup |
| Backup Storage | Dedicated 100 GiB virtual disk |

## Technologies and Skills Demonstrated

- Windows Server Administration
- Active Directory Domain Services
- DNS
- Microsoft Hyper-V
- Group Policy Management
- PowerShell
- Windows Event Viewer
- SMB and NTFS Permissions
- Role-Based Access Control
- Identity and Access Management
- Security Hardening
- Backup and Disaster Recovery
- Technical Troubleshooting
- Incident Management

## 1. Active Directory Administration

Implemented a centralised Active Directory environment with departmental organisational units, domain user accounts and security groups.

| Department | Test User | Security Group |
|---|---|---|
| IT | James Carter | GG-IT-Users |
| HR | Emily Johnson | GG-HR-Users |
| Finance | David Wilson | GG-Finance-Users |

Configured a domain-joined Windows workstation to validate authentication, Group Policy application and departmental resource access.

## 2. Group Policy and Drive Mapping

Implemented automated network drive mapping through Group Policy Preferences and security group-based item-level targeting.

| Resource | Drive | Authorised Group |
|---|---|---|
| IT | I: | GG-IT-Users |
| HR | H: | GG-HR-Users |
| Finance | F: | GG-Finance-Users |
| Webserver | W: | GG-IT-Users |

### Troubleshooting Scenario

Identified an incorrect security group targeting configuration that caused the Webserver drive to appear for an unauthorised department.

Corrected the targeting configuration, refreshed Group Policy and verified departmental drive mappings using PowerShell and the net use command.

## 3. File Server and Access Management

Implemented departmental file shares using SMB share permissions and NTFS security permissions.

Validated:

- Authorised departmental access.
- Restricted cross-department access.
- Security group-based resource allocation.
- Permission inheritance.
- Administrative access.

## 4. Domain Security Hardening

Configured domain password and account lockout policies.

| Security Setting | Configuration |
|---|---|
| Minimum password length | 14 characters |
| Password complexity | Enabled |
| Password history | 24 passwords |
| Minimum password age | 1 day |
| Maximum password age | No periodic expiry |
| Account lockout threshold | 10 failed attempts |
| Account lockout duration | 15 minutes |
| Lockout observation window | 15 minutes |
| Reversible encryption | Disabled |

These settings represent the security baseline selected for the lab environment.

## 5. Security Auditing and Incident Investigation

Configured advanced security auditing for:

- Credential validation.
- Kerberos authentication.
- User account management.

Simulated an account lockout incident and investigated the authentication failure using PowerShell and Windows Security Event Logs.

| Event ID | Description |
|---|---|
| 4740 | User account locked out |
| 4767 | User account unlocked |

Successfully restored user access and verified authentication and network drive connectivity.

## 6. Backup and Disaster Recovery

Installed and configured Windows Server Backup on DC01.

### Backup Configuration

| Setting | Configuration |
|---|---|
| Backup destination | REXTECH-Backup (E:) |
| Storage capacity | 100 GiB |
| File system | NTFS |
| Backup scope | System State and departmental file shares |
| Backup frequency | Daily |
| Scheduled time | 11:00 PM |
| VSS configuration | VSS Copy Backup |
| Target RPO | 24 hours |

### Backup Execution Results

| Backup | Data Transferred | Result |
|---|---|---|
| Initial System State backup | 12.14 GB | Successful |
| Combined System State and file backup | 12.13 GB | Successful |

## 7. File Recovery Incident

### Incident Reference: INC-REX-001

**Scenario:** A Finance employee accidentally deletes a departmental document.

**Affected resource:** Finance-Recovery-test.txt

**Recovery procedure:**

1. Verified successful backup execution.
2. Located the appropriate recovery point.
3. Confirmed the document existed in the backup catalogue.
4. Simulated accidental file deletion.
5. Verified the document was missing.
6. Restored the document to its original location.
7. Verified restored file contents.
8. Inspected NTFS and SMB permissions.
9. Validated authorised Finance user access.
10. Confirmed unauthorised HR user access was denied.

### Recovery Validation

| Test | Result |
|---|---|
| File restoration | PASS |
| Original file location | PASS |
| Visual content integrity | PASS |
| Expected NTFS permissions | PASS |
| Expected SMB permissions | PASS |
| Authorised Finance user read access | PASS |
| Unauthorised HR access restriction | PASS |

**Technical validation status: Completed**

## 8. Administrative and Diagnostic Commands

```powershell
whoami
hostname
net use
gpupdate /force
gpresult /r /scope user
Get-ADUser
Get-Disk
Get-ChildItem "\\DC01.rextech.local\Finance"
```

These commands were used to investigate authentication, Group Policy, storage configuration and network resource access.

## 9. Technical Documentation and Evidence

Supporting screenshots and detailed implementation documentation will be organised into the following categories:

- Infrastructure architecture
- Active Directory administration
- Group Policy configuration
- File sharing and permissions
- Security hardening
- Security auditing
- Backup configuration
- File recovery and incident resolution

## 10. Limitations and Future Improvements

The current implementation is a controlled lab environment rather than a production deployment.

Planned improvements include:

- Validate unattended scheduled backup execution.
- Implement Veeam Backup & Replication Community Edition.
- Test Active Directory System State restoration.
- Implement independent and offsite backup storage.
- Measure actual recovery time.
- Implement checksum-based data integrity validation.
- Extend infrastructure monitoring and PowerShell automation.

## Project Status

- [x] Active Directory deployment
- [x] Domain workstation integration
- [x] Group Policy administration
- [x] Departmental drive mapping
- [x] Role-based access controls
- [x] Domain security hardening
- [x] Security auditing
- [x] Account lockout investigation
- [x] Manual backup execution
- [x] Automated backup scheduling configuration
- [x] File-level backup
- [x] File recovery and security validation
- [ ] Unattended backup execution validation
- [ ] Complete technical documentation
- [ ] Veeam implementation

## Author

**Rexford Amoah**

IT Support Engineer | Systems Administration | Infrastructure

Independent technical portfolio project demonstrating practical enterprise IT administration, security and disaster recovery skills.
