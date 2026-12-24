# Active Directory & Windows Security Home Lab

## Project Overview

This project simulates an enterprise Active Directory
environment using Windows Server 2019, Windows 10 Pro
and Oracle VirtualBox.

The project focuses on Active Directory administration,
Group Policy management, security hardening,
authentication monitoring and security event investigation.



## Lab Architecture

The following diagram illustrates the isolated Active
Directory home lab deployed using Oracle VirtualBox.
It consists of one Windows Server 2019 domain controller
(DC01) and one Windows 10 Pro domain-joined workstation
(CLIENT01), connected through the AD-LAB internal network.

The diagram highlights domain services, centralized
Group Policy management, authentication auditing and
security event monitoring.

![Active Directory Lab Architecture](architecture/AD_Lab_Architecture.png)

---


## 1. Lab Environment and Virtualization

The lab was deployed using Oracle VirtualBox to simulate an isolated enterprise Windows domain environment.

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Domain Controller | Windows Server 2019 |
| Client | Windows 10 Pro |
| Domain | corp.example.test |
| DC01 IP | 192.168.10.10 |
| CLIENT01 IP | 192.168.10.20 |
| Subnet Mask | 255.255.255.0 |
| Network Mode | Internal Network |
| Virtual Network Name | AD-LAB |
| Network Subnet | 192.168.10.0/24 |
| CLIENT01 DNS Server | 192.168.10.10 |
| NetBIOS Domain | CORP |

### Virtualization Verification

![Virtualization Enabled](screenshots/01-virtualization-enabled.png)

### Windows 10 Pro Verification

![Windows 10 Pro](screenshots/02-windows10-pro-verification.png)

### Domain Controller VM Configuration

![DC01 Configuration](screenshots/03-dc01-vm-configuration.png)

### Windows Server Installation

![Windows Server Installation](screenshots/04-windows-server-installation.png)




## 2. Domain Controller and Network Configuration

Configured static IPv4 addressing and internal DNS resolution to establish communication between the domain controller and the Windows 10 workstation.

### DC01 Static IP Configuration

![DC01 Static IP](screenshots/Correct%20DC01%20static%20IP%20and%20DNS%20configuration.png)

### CLIENT01 Network Configuration

![Client Network Configuration](screenshots/client-network-configuration.png)

### Client and Domain Controller Connectivity

![Connectivity Verification](screenshots/Client_DC_Connectivity_Verified.png)

### DNS and Network Verification

![DNS Verification](screenshots/client-connectivity-and-dns.png)




## 3. Active Directory Domain Services Installation and Deployment

Installed the Active Directory Domain Services (AD DS) role on Windows Server 2019 and promoted DC01 to the first domain controller in a new Active Directory forest.

| Component | Configuration |
|---|---|
| Domain Controller | DC01 |
| Forest Name | corp.example.test |
| Domain Name | corp.example.test |
| NetBIOS Name | CORP |
| Forest Functional Level | Windows Server 2016 |
| Domain Functional Level | Windows Server 2016 |
| DNS Server | Enabled |
| Global Catalog | Enabled |

### AD DS Role Installation

![AD DS Installation](screenshots/Successful%20AD%20DS%20role%20installation.png)

### Active Directory Domain Configuration

![Domain Configuration](screenshots/ad-domain-configuration.png)

### Domain Controller Options

![Domain Controller Options](screenshots/Domain%20controller%20options%2C%20functional%20levels%2C%20DNS%20and%20Global%20Catalog%20configuration.png)

### NetBIOS Domain Configuration

![NetBIOS Configuration](screenshots/CORP_NetBIOS_Configuration.png)

### Prerequisites Verification

![Prerequisites Passed](screenshots/ad-prerequisites-passed.png)

### Domain Controller Critical Services

![Critical Services](screenshots/DC01_Critical_Services.png)

### SYSVOL and NETLOGON Verification

![SYSVOL and NETLOGON](screenshots/SYSVOL_NETLOGON_Share_Verification.png)






## 4. Domain Health and DNS Verification

Performed domain controller health checks using native Windows administrative tools and PowerShell to validate Active Directory services, DNS resolution and domain controller availability.

### Domain Controller Health Check

![DC01 Health Check](screenshots/DC01_Health_Check.png)

### Active Directory Diagnostic Verification

![DC Diagnostic Verification](screenshots/dc-health-verification.png)

### DNS Diagnostic Results

![DNS Diagnostics](screenshots/dns-diagnostic-results.png)

### LDAP DNS SRV Record Verification

![DNS SRV Records](screenshots/dns-srv-record-verification.png)

### DFS Replication Recovery Verification

![DFSR Recovery](screenshots/dfsr-recovery-verification.png)

### Domain Controller Discovery

![Domain Controller Discovery](screenshots/domain-controller-discovery.png)

### Validation Results

- Verified domain controller advertising.
- Confirmed SYSVOL and NETLOGON availability.
- Verified internal domain DNS resolution.
- Confirmed LDAP SRV record registration.
- Validated DFS Replication recovery following an unexpected shutdown.
- Successfully discovered the domain controller from CLIENT01.
- External DNS forwarding checks reported timeouts in the isolated lab environment.





## 5. Windows 10 Client Domain Join and Authentication

Successfully joined the Windows 10 Pro workstation (CLIENT01) to the corp.example.test Active Directory domain and verified centralized domain authentication.

### Successful Domain Join

![CLIENT01 Domain Join](screenshots/CLIENT01_Successful_Domain_Join.png)

### Domain User Login Verification

![Domain User Login](screenshots/AD_Domain_User_Login_Verification.png)

### Domain User Security Group Verification

![Security Group Verification](screenshots/AD_User_Security_Group_Verification.png)

### Workstation Organizational Unit Assignment

![Workstation OU](screenshots/AD_Client01_Workstation_OU.png)

### Validation Results

- Successfully joined CLIENT01 to the Active Directory domain.
- Verified domain user authentication.
- Confirmed domain security group membership using whoami /groups.
- Verified standard user access.
- Moved CLIENT01 into the dedicated WORKSTATION organizational unit for centralized management.





## 6. Organizational Units, User Accounts and Security Groups

Designed a structured Active Directory environment to simulate enterprise departmental identity and access management.

### Organizational Unit Structure

Created a dedicated Corp organizational unit with the following child OUs:

- FINANCE
- HR
- IT
- SECURITY GROUPS
- SERVERS
- SERVICE ACCOUNTS
- WORKSTATION

![Organizational Unit Structure](screenshots/AD_OU_Structure.png)


### Active Directory Organizational Architecture

The following diagram illustrates the domain hierarchy,
organizational units, departmental user accounts,
security groups, workstation placement and Group
Policy configuration.

![Active Directory Organizational Architecture](architecture/AD_Organizational_Structure.png)

### Departmental User Accounts

Created six domain user accounts across three departments.

| Department | User Accounts | Security Group |
|---|---|---|
| IT | John Smith, David Wilson | GG_IT |
| HR | Sarah Johnson, Emily Brown | GG_HR |
| Finance | Michael Davis, Robert Taylor | GG_FINANCE |

### Departmental Security Groups

![Departmental Security Groups](screenshots/ad-department-security-groups.png)

### IT and HR Group Membership Verification

![IT and HR Group Verification](screenshots/AD_IT_HR_Group_Verification.png)

### Finance Group Membership Verification

![Finance Group Verification](screenshots/AD_Finance_Group_Verification.png)

### Validation Results

- Established a structured organizational unit hierarchy.
- Created six departmental domain user accounts.
- Configured three departmental security groups.
- Assigned users to their respective security groups.
- Verified group membership using PowerShell.
- Established a foundation for centralized Group Policy management and least-privilege access.




## 7. Group Policy Management and Access Restrictions

Implemented department-specific Group Policy restrictions to simulate centralized security administration in an enterprise Active Directory environment.

### Group Policy Configuration

| Setting | Configuration |
|---|---|
| GPO Name | GPO_HR_ControlPanel_Restriction |
| Linked OU | HR |
| Policy Type | User Configuration |
| Policy Setting | Prohibit access to Control Panel and PC settings |
| Policy Status | Enabled |
| Target Department | HR |

### Group Policy Link Verification

![HR GPO Link](screenshots/GPO_HR_ControlPanel_Restriction_Link.png)

### Control Panel Restriction Configuration

![GPO Configuration](screenshots/GPO_HR_ControlPanel_Restriction_Enabled.png)

### IT User Testing - Access Allowed

Logged in as John Smith from the IT department and verified that Control Panel remained accessible.

![IT User Access Allowed](screenshots/GPO_IT_User_ControlPanel_Access_Allowed.png)

### HR User Testing - Access Denied

Logged in as Sarah Johnson from the HR department and verified that Control Panel access was restricted by Group Policy.

![HR User Access Denied](screenshots/GPO_HR_User_ControlPanel_Access_Denied.png)

### Group Policy Application Verification

Used gpresult to verify that the intended Group Policy was successfully applied to the HR user.

![GPResult Verification](screenshots/GPO_HR_Policy_GPResult_Verification.png)

### Security Testing Results

| Test | Expected Result | Actual Result | Status |
|---|---|---|---|
| IT user Control Panel access | Allowed | Allowed | Passed |
| HR user Control Panel access | Denied | Denied | Passed |
| HR GPO application | Applied | Applied | Passed |
| Department-specific restriction | Enforced | Enforced | Passed |

### Skills Demonstrated

- Group Policy Object creation and management.
- Organizational unit-based policy targeting.
- Centralized security policy enforcement.
- Department-specific access restrictions.
- Positive and negative security testing.
- Group Policy troubleshooting and verification.






## 8. Domain Password Policy and Account Lockout Security Hardening

Hardened the Default Domain Policy to strengthen password security and reduce the risk of brute-force authentication attempts within the Active Directory environment.

### Domain Password Policy

| Security Setting | Configured Value |
|---|---|
| Minimum Password Length | 14 characters |
| Password Complexity | Enabled |
| Password History | 24 passwords |
| Maximum Password Age | 0 days (no periodic expiration) |
| Minimum Password Age | 1 day |
| Reversible Encryption | Disabled |

### Original Password Policy

![Original Password Policy](screenshots/Default_Password_Policy_Before.png)

### Minimum Password Length Configuration

![Minimum Password Length](screenshots/Password_Policy_Minimum_Length_14.png)

### Password Policy Verification

![Password Policy Verification](screenshots/Password_Policy_Verification.png)

### Account Lockout Policy

Configured account lockout settings to restrict repeated unsuccessful authentication attempts.

| Security Setting | Configured Value |
|---|---|
| Account Lockout Threshold | 10 failed attempts |
| Account Lockout Duration | 15 minutes |
| Reset Account Lockout Counter | 15 minutes |

### Account Lockout Policy Configuration

![Account Lockout Configuration](screenshots/Account_Lockout_Policy_Configuration.png)

### Effective Domain Security Policy Verification

Verified the effective password and account lockout settings using the PowerShell command:

```powershell
Get-ADDefaultDomainPasswordPolicy
```

![Domain Security Policy Verification](screenshots/Domain_Password_And_Lockout_Policy_Verification.png)

### Security Benefits

- Strengthened domain password requirements.
- Reduced exposure to repeated password guessing.
- Prevented immediate reuse of previous passwords.
- Implemented centralized domain security controls.
- Verified effective security settings using PowerShell.

### Skills Demonstrated

- Active Directory security hardening.
- Default Domain Policy management.
- Password policy administration.
- Account lockout configuration.
- PowerShell-based security verification.




## 9. Account Lockout Testing and Security Event ID 4740 Investigation

Conducted a controlled authentication failure simulation using a standard domain user account to validate account lockout enforcement and investigate associated Windows Security events.

### Test Environment

| Component | Details |
|---|---|
| Test Account | David Wilson |
| Department | IT |
| Source Workstation | CLIENT01 |
| Domain Controller | DC01 |
| Lockout Threshold | 10 failed attempts |
| Security Event ID | 4740 |
| Event Description | A user account was locked out |

### Account Lockout Baseline

Verified the initial account lockout status and failed password counter before conducting the test.

![Account Lockout Baseline](screenshots/Account_Lockout_Test_Baseline.png)

### Failed Authentication Counter Investigation

Observed that a single unsuccessful interactive login
attempt could increment the failed password counter
more than once during controlled authentication testing.

This demonstrated that the number of manually entered
incorrect passwords does not necessarily correspond
directly to the domain controller's failed password
counter.

The exact cause of the additional counter increment
was not conclusively established.

![Failed Password Counter](screenshots/Duplicate%20failed%20password%20counter%20verification.png)

### Account Lockout Enforcement

Successfully validated account lockout enforcement on the domain-joined workstation.

![Account Lockout Enforcement](screenshots/Account%20lockout%20policy%20successfully%20enforced%20on%20the%20domain-joined%20workstation.png)

### Security Event Detection

Investigated Windows Security logs on the domain controller to identify the account lockout event.

![Account Lockout Event Detection](screenshots/Detection%20of%20an%20account%20lockout%20event%20using%20Windows%20Security%20logs.png)

### Event ID 4740 Investigation

Analyzed Event ID 4740 to investigate the affected domain user account.

![Event ID 4740 Investigation](screenshots/Investigation%20of%20a%20locked-out%20domain%20user%20through%20Windows%20Security%20Event%20ID%204740.png)

### Lockout Source Identification

Examined the event details to investigate the originating workstation associated with the account lockout.

![Lockout Source Identification](screenshots/Event_4740_Lockout_Source_Identified.png)

### Security Investigation Outcomes

- Validated account lockout policy enforcement.
- Investigated failed authentication attempts.
- Detected Windows Security Event ID 4740.
- Investigated the affected domain user account.
- Examined the originating workstation information.
- Correlated authentication activity with security policy enforcement.

### SOC Analyst Skills Demonstrated

- Windows Security event log analysis.
- Authentication failure investigation.
- Account lockout detection.
- Security event correlation.
- Incident source identification.
- Controlled security testing.
- Security evidence documentation.







## 10. Advanced Security Auditing and GPO Troubleshooting

Configured advanced Windows security auditing on the domain controller to improve authentication visibility and support security incident investigations.

### Advanced Audit Policy Configuration

| Configuration | Value |
|---|---|
| GPO Name | GPO_DC_Advanced_Audit_Policy |
| Linked OU | Domain Controllers |
| Policy Scope | Computer Configuration |
| Credential Validation | Success and Failure |
| Kerberos Authentication Service | Success and Failure |
| Kerberos Service Ticket Operations | Success and Failure |
| Advanced Audit Policy Override | Enabled |
| Target System | DC01 |

![Advanced Audit Policy Configuration](screenshots/Advanced_Audit_Policy_Configuration.png)

### Advanced Audit GPO Link Verification

![Advanced Audit GPO Link](screenshots/DC_Advanced_Audit_GPO_Link_Verified.png)

### Advanced Audit Policy Override

Configured the advanced audit policy override setting to ensure that audit subcategory settings take precedence over legacy audit category settings.

![Audit Policy Override](screenshots/Advanced_Audit_Policy_Override.png)

### Credential Validation Auditing

![Credential Validation Auditing](screenshots/Audit_Credential_Validation_Configured.png)

### Kerberos Authentication Auditing

![Kerberos Authentication Auditing](screenshots/Audit_Kerberos_Authentication_Configured.png)

### Audit Policy Application Issue

Investigated an issue involving the application of advanced audit policy settings on the domain controller.

![Audit Policy Application Issue](screenshots/Audit_Policy_Application_Issue.png)

### GPO Link Precedence Investigation

![GPO Link Precedence](screenshots/DC_Audit_GPO_Link_Precedence.png)

### SYSVOL Audit Configuration Verification

Examined the audit policy configuration stored within SYSVOL during troubleshooting.

![SYSVOL Audit Configuration](screenshots/SYSVOL_Audit_CSV_Verification.png)

### Audit Client-Side Extension Investigation

Investigated missing Group Policy Client-Side Extension (CSE) metadata as part of the troubleshooting process.

![Missing Audit CSE Metadata](screenshots/_Missing_Audit_CSE_Metadata.png)

### Audit CSE Metadata Repair

![Audit CSE Metadata Repair](screenshots/Audit_CSE_Metadata_Repaired.png)

### Final Advanced Audit Policy Verification

Verified the effective audit policy configuration using the native Windows auditpol utility.

```powershell
auditpol /get /category:*
```

![Final Audit Policy Verification](screenshots/Advanced_Audit_Policy_Final_Verification.png)

### Group Policy Backup

![Advanced Audit GPO Backup](screenshots/Advanced_Audit_GPO_Backup.png)

### Skills Demonstrated

- Advanced Windows security audit policy configuration.
- Authentication and credential validation auditing.
- Group Policy application troubleshooting.
- GPO link precedence investigation.
- SYSVOL policy configuration analysis.
- Group Policy Client-Side Extension troubleshooting.
- Effective audit policy verification using auditpol.
- Group Policy backup and configuration preservation.




## 11. Authentication Failure Investigation - Event IDs 4771 and 4776

Conducted controlled authentication failure testing within the Active Directory lab to investigate Windows Security events and validate authentication monitoring capabilities.

### Security Events Investigated

| Event ID | Description | Security Context |
|---|---|---|
| 4771 | Kerberos pre-authentication failed | Kerberos authentication failure |
| 4776 | The computer attempted to validate the credentials for an account | NTLM credential validation |
| 4740 | A user account was locked out | Account lockout enforcement |

### Authentication Event Investigation

![Authentication Event Investigation](screenshots/Authentication_Event_Investigation.png)

### Event ID 4771 and 4776 Detection

Examined Windows Security logs on DC01 to identify authentication-related security events.

![Authentication Event Detection](screenshots/Kerberos_4771_4776_Event_Detection.png)

### Kerberos Event ID 4771 - Account Information

Examined the account information associated with the Kerberos pre-authentication failure.

![Kerberos Account Information](screenshots/Kerberos_4771_Account_Information.png)

### Kerberos Event ID 4771 - Failure Code Analysis

Investigated the Kerberos failure code to understand the authentication failure.

![Kerberos Failure Code](screenshots/Kerberos_4771_Failure_Code.png)

### Security Monitoring Use Cases

- Detection of unsuccessful authentication attempts.
- Identification of potential password guessing activity.
- Investigation of Kerberos authentication failures.
- Monitoring of domain credential validation activity.
- Correlation of authentication failures with account lockout events.
- Identification of suspicious authentication patterns.

### SOC Analyst Skills Demonstrated

- Windows Event Viewer.
- Windows Security log analysis.
- Kerberos authentication investigation.
- Credential validation monitoring.
- Security event interpretation.
- Authentication incident investigation.
- Security event correlation.






## 12. Security Evidence Collection, Export and SHA256 Integrity Verification

Collected and preserved Windows Security event evidence from the Active Directory lab to demonstrate security investigation documentation and evidence integrity verification.

### Security Event Export

Exported relevant authentication event evidence for further investigation and documentation.

![Security Event Export](screenshots/Kerberos_Event_Export.png)

### Exported Event Verification

![Exported Event Verification](screenshots/Exported_Event_Verification.png)

### Original SHA256 Hash Verification

Generated and verified the SHA256 hash of the original security event evidence before transferring it.

![Original SHA256 Hash](screenshots/Kerberos_4771_Original_SHA256_Verified.png)

### Evidence Transfer

Transferred collected security evidence to the project storage location for documentation and preservation.

![Evidence Transfer](screenshots/Lab_Evidence_Transfer_Verified.png)

### Post-Transfer SHA256 Hash Verification

Calculated the SHA256 hash after transferring the evidence to verify its integrity.

![Post-Transfer SHA256 Hash](screenshots/Post_Transfer_SHA256_Hash.png)

### Evidence Integrity Verification

Compared the original and post-transfer SHA256 hashes to verify that the evidence remained unchanged during the transfer process.

![SHA256 Integrity Verification](screenshots/SHA256_Integrity_Verification.png)

### Evidence Files Verification

![Evidence Files Verification](screenshots/Evidence_Files_Verification.png)

### Group Policy Backup Preservation

Preserved Group Policy backup files as part of the lab configuration and security documentation.

![GPO Backup Transfer](screenshots/GPO_Backup_Transfer_Verified.png)

### Evidence Management Workflow


The following diagram illustrates the authentication
security investigation process, from controlled failed
authentication testing to Windows Security event
analysis, evidence collection and integrity verification.

![Security Investigation Workflow](architecture/Security_Investigation_Workflow.png)

1. Identify relevant Windows Security events.
2. Export security event evidence.
3. Generate the original SHA256 hash.
4. Transfer evidence to the project storage location.
5. Generate the post-transfer SHA256 hash.
6. Compare hash values to verify evidence integrity.
7. Preserve evidence and configuration backups.

### Skills Demonstrated

- Security event evidence collection.
- Windows event log export.
- SHA256 cryptographic hashing.
- Evidence integrity verification.
- Digital evidence preservation.
- Group Policy backup preservation.
- Digital forensics and incident response fundamentals.
- Security investigation documentation.




## 13. Troubleshooting, Lessons Learned and Project Conclusion

Throughout the project, several infrastructure and security configuration issues were encountered and investigated using native Windows administrative tools, PowerShell and diagnostic utilities.

### Client Network Connectivity Troubleshooting

Investigated network connectivity and DNS configuration issues affecting communication between the domain controller and client workstation.

![Client Connectivity Troubleshooting](screenshots/troubleshooting-client-connectivity-failure.png)

### Server Manager Configuration Error

Investigated a Server Manager configuration issue encountered following an unexpected shutdown.

![Server Manager Troubleshooting](screenshots/troubleshooting-server-manager-config-error.png)

### DFS Replication Recovery

Investigated DFS Replication events following an unexpected domain controller shutdown and verified successful recovery.

![DFSR Troubleshooting](screenshots/troubleshooting-dfsr-event-recovery.png)

### Technical Challenges

| Challenge | Investigation Approach |
|---|---|
| Client connectivity issues | Network and DNS diagnostics |
| DNS resolution issues | DNS queries and SRV record verification |
| Server Manager configuration error | Configuration error investigation |
| DFS Replication errors | Windows event log analysis and recovery verification |
| Unexpected failed password counter increments | Authentication counter investigation |
| Advanced audit policy application failure | GPO, SYSVOL and CSE metadata investigation |

### Tools and Technologies Used

- Oracle VirtualBox
- Windows Server 2019
- Windows 10 Pro
- Active Directory Domain Services
- Active Directory Users and Computers
- DNS Manager
- Group Policy Management Console
- Windows Event Viewer
- Windows PowerShell
- Windows Command Prompt
- DCDiag
- NSLookup
- NLTest
- GPResult
- AuditPol
- SHA256 cryptographic hashing

### Key Lessons Learned

- Active Directory depends heavily on correct DNS configuration.
- Organizational units and security groups serve different administrative purposes.
- Security policies must be validated through practical testing.
- Effective audit settings should be verified rather than assumed.
- Windows Security logs provide valuable authentication investigation evidence.
- Systematic troubleshooting is essential for identifying configuration issues.
- Cryptographic hashes help verify digital evidence integrity.
- Technical documentation improves investigation reproducibility.

### Project Conclusion

Successfully deployed, configured and hardened an
isolated virtual Active Directory environment that
simulates foundational enterprise Windows infrastructure
and security operations.

Validated selected security controls through practical
testing, authentication event investigation and
effective policy verification.

The project covered domain controller deployment, centralized identity management, Group Policy administration, domain security hardening, authentication monitoring, security event investigation and digital evidence integrity verification.

This hands-on lab strengthened practical skills relevant to SOC analysis, Windows security administration, Active Directory administration and cybersecurity incident investigation.

### Future Enhancements

- Windows Event Forwarding and centralized log collection.
- SIEM integration using Wazuh or Splunk.
- Sysmon deployment and endpoint monitoring.
- PowerShell security monitoring and automation.
- Additional Active Directory security hardening.
- MITRE ATT&CK-based detection scenarios.
- Incident response playbook development.

---

**Project Type:** Personal Cybersecurity Home Lab

**Focus Areas:** Active Directory, Windows Security, SOC Operations, Security Hardening, Authentication Monitoring and Digital Evidence Preservation.

**Environment:** Isolated virtual lab for educational and authorized security testing.


