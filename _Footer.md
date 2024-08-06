
# Phase 1: Preparation - Done
## 1.  Environment Accessment Before
  ○ SCCM current version is 2211 that can support BitLocker management for Windows 10/11 devices in Olympus China .
  ○ Microsoft SQL server version 2019 meets the requirements for BitLocker configuration.
  ○ Reporting service role already exists on server SCCM-SH01
  ○ Other server components are ready for BitLocker 
## 2. Plan BitLocker Management
● The scope of BitLocker rollout
  ○ New Windows 11 devices
  ○ Existed Windows 10 & 11 devices
● BitLocker policies and settings
  ○ Enabled OS driver BitLocker Encryption and client management. For configuration details, refer to the document "BitLocker Settings Reference in SCCM_202407.xlsx"
  ○ BitLocker will encrypt OS drive (used disk space only). Fixed and external driver will be left as "not configured".
  ○ BitLocker recovery key will be backed up to SCCM SQL database automatically.
● BitLocker Maintenance and Operation
  ○ SCCM Helpdesk portal (http://sccm-sh01/helpdesk)
    ■ Service Desk & Field Service engineers can grant access to this portal to help user unlock
    ■ EUC-SCCM & Host-SCCM admins can manage this portal and audit activities
  ○ SCCM Reporting & Compliance
    ■ SCCM built-in reporting services
    ■ SQL database query

# Phase 2: Policy Configuration - Done

## 1. Create BitLocker Management Control Policy
* Navigate to Assets and Compliance > Endpoint Protection > BitLocker Management in the SCCM console.
* Right-click and select Create BitLocker Management Control Policy.
* Define the encryption method and choose the drive types to be encrypted (e.g., Operating System Drive, Fixed Data Drive).
* Determine where to store BitLocker recovery key: AD DC or SCCM SQL database, or both places.
``USE CM_SH0``
``IF NOT EXISTS (SELECT name FROM sys.symmetric_keys WHERE name = '##MS_DatabaseMasterKey##')``
``BEGIN``
    ``CREATE MASTER KEY ENCRYPTION BY PASSWORD = 'DXCSCCM_MasterKey'``
``END``

``IF NOT EXISTS (SELECT name from sys.certificates WHERE name = 'BitLockerManagement_CERT')``
``BEGIN``
    ``CREATE CERTIFICATE BitLockerManagement_CERT AUTHORIZATION RecoveryAndHardwareCore``
    ``WITH SUBJECT = 'BitLocker Management',``
    ``EXPIRY_DATE = '20391022'``

    ``GRANT CONTROL ON CERTIFICATE ::BitLockerManagement_CERT TO RecoveryAndHardwareRead``
    ``GRANT CONTROL ON CERTIFICATE ::BitLockerManagement_CERT TO RecoveryAndHardwareWrite``
``END``
``USE CM_SH0``
``BACKUP CERTIFICATE BitLockerManagement_CERT TO FILE = 'C:\BitLockerManagement_CERT'``
    ``WITH PRIVATE KEY ( FILE = 'C:\BitLockerManagement_CERT_KEY',``
        ``ENCRYPTION BY PASSWORD = 'DXCSCCM_MasterKey')``
`> `
## 2. Policy Deployment
* Deploy the created BitLocker policies to a test collection of devices.
* Monitor policy application and compliance status.


# Phase 3: Testing

## 1. Pilot Testing
* Select a small group of devices for pilot testing.
* Validate that BitLocker encryption is applied correctly and recovery information is stored securely.

2. Feedback and Adjustment
● Gather feedback from the pilot test group.
● Adjust policies and deployment strategy based on the feedback.


Phase 4: Deployment

1. Rollout to Production
● Deploy BitLocker policies to the broader device collection in phases.
● Monitor deployment progress and compliance status.

2. User Communication
● Inform users about the BitLocker deployment and provide guidance on how it affects them.
● Offer support channels for users to report issues or seek help.


Phase 5: Maintenance and Reporting

1. Ongoing Management
● Regularly review and update BitLocker policies as needed.
● Ensure recovery information is being backed up and is accessible for authorized personnel.

2. Reporting
● Utilize SCCM reporting features to track BitLocker status and compliance across the organization.
● Generate reports for audit purposes and to identify non-compliant devices.




.\mbamwebsiteinstaller.ps1 -SqlServerName SCCM-SH01.cna.olympus.global -SqlDatabaseName CM_SH0 -ReportWebServiceUrl http://sccm-sh01/ReportServer -HelpdeskUsersGroupName "CNA\SG-OCN-CMClientAdmin" -HelpdeskAdminsGroupName "CNA\SG-OCN-CMSDTeam" -MbamReportUsersGroupName "CNA\SG-OCN-CMReportViewer" -SiteInstall Bothhttps://learn.microsoft.com/en-us/mem/configmgr/protect/deploy-use/bitlocker/setup-websites
https://webserver.contoso.com/HelpDesk
http://sccm-sh01/helpdesk
Service Desk and Field Service EEs can access BitLocker Helpdesk portal, http://sccm-sh01/helpdesk, intranet only to assit end users to manage TPM and perform drive recovery actions. 
Roles and Access Control: 

Contact EUC-SCCM team or Hosting-SCCM team grant permission to access the BitLocker Helpdesk portal. 