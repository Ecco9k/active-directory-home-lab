# Rivera Studios — Enterprise Active Directory Home Lab

## Project Overview

I designed and implemented a simulated enterprise IT environment for a fictional company called Rivera Studios. The purpose of this project was to gain hands-on experience with Windows Server administration, Active Directory, network configuration, Group Policy, and secure departmental file sharing.

This project demonstrates practical skills relevant to IT Support, Help Desk, Desktop Support, and Junior System Administrator positions.

## Technologies Used

- Windows Server 2025 Standard Evaluation
- Windows 11 Pro
- Active Directory Domain Services (AD DS)
- Domain Name System (DNS)
- Group Policy Management (GPMC)
- NTFS and SMB Share Permissions
- Oracle VirtualBox
- VMware Workstation
- Windows Command Prompt

## Lab Environment

| Component | Configuration |
|---|---|
| Company | Rivera Studios |
| Domain | ad.riverastudios.test |
| Domain Controller | RIVERA-DC01 |
| Client Workstation | Rivera-PC01 |
| Server IP Address | 192.168.50.10 |
| Subnet Mask | 255.255.255.0 |
| DNS Server | 192.168.50.10 |

![Lab Environment](screenshots/12-lab-environment.png)

## Network Architecture

```mermaid
flowchart TD
    A["RIVERA-DC01<br/>Windows Server 2025<br/>192.168.50.10<br/>AD DS / DNS / SMB"]
    B["Private Lab Network<br/>192.168.50.0/24"]
    C["Rivera-PC01<br/>Windows 11 Pro"]
    A --- B
    B --- C
    C --- D["IT User - Alex Morgan"]
    C --- E["Sales User - Sarah Mitchell"]
```

## 1. Windows Server Deployment

I created a virtual machine and installed Windows Server 2025 Standard Evaluation with Desktop Experience.

![Virtual Machine Configuration](screenshots/01-vm-configuration.png)

![Windows Server Installation](screenshots/02-server-installation.png)

## 2. Network Configuration

I configured a static IPv4 address and assigned the server as its own DNS server to support Active Directory domain services.

![Static IP Configuration](screenshots/04-static-ip-configuration.png)

I verified the network configuration using:

```cmd
ipconfig /all
```

![Network Verification](screenshots/05-network-verification.png)

## 3. Active Directory Deployment

I installed Active Directory Domain Services and promoted the server to a domain controller for a new forest named `ad.riverastudios.test`.

![AD DS Installation](screenshots/06-ad-ds-installation.png)

![Domain Controller Configuration](screenshots/07-domain-controller-setup.png)

![Prerequisites Check](screenshots/08-prerequisites-check.png)

## 4. Organizational Units and User Management

I created an organizational structure representing five departments within Rivera Studios.

- Information Technology
- Sales
- Marketing
- Design
- Human Resources

![Organizational Units](screenshots/10-organizational-units.png)

I created departmental user accounts to simulate employee access within the organization.

| Employee | Username | Department |
|---|---|---|
| Alex Morgan | amorgan | IT |
| Sarah Mitchell | smitchell | Sales |

![User Account Creation](screenshots/11-user-creation.png)

## 5. Domain Authentication

I joined the Windows 11 workstation to the Active Directory domain and verified successful domain authentication using the following commands:

```cmd
whoami
hostname
echo %LOGONSERVER%
```

![Domain Authentication](screenshots/13-domain-login-verification.png)

## 6. Security Group Management

I configured departmental security groups to manage access to company resources.

- SG-IT-Staff
- SG-Sales-Staff

This approach allows permissions to be managed through group membership rather than assigning permissions individually.

![Security Group Creation](screenshots/14-security-group-creation.png)

![Group Membership](screenshots/15-group-membership.png)

## 7. Group Policy Implementation

I created a Group Policy Object named `Sales - Restrict Control Panel` and linked it to the Sales organizational unit.

The policy prevents Sales employees from accessing Control Panel and PC settings while leaving IT employees unaffected by this restriction.

![GPO Creation](screenshots/16-gpo-creation.png)

![GPO Configuration](screenshots/17-gpo-configuration.png)

### Sales User Verification

I verified that the policy was successfully applied to the Sales user.

![Sales Group Policy Verification](screenshots/30-sales-gpo-verification.png)

![Control Panel Restricted](screenshots/18-gpo-restriction-success.png)

### IT User Verification

I confirmed that the IT user could still access Control Panel.

![IT Group Policy Verification](screenshots/31-it-gpo-verification.png)

![IT Control Panel Access](screenshots/19-it-unrestricted-access.png)

## 8. Secure Departmental File Sharing

I created separate departmental folders on the Windows Server.

```text
C:\CompanyShares
├── IT
└── Sales
```

![Departmental Folders](screenshots/20-department-folders.png)

### NTFS Permissions

I disabled inherited permissions and configured department-specific access while maintaining administrative and SYSTEM permissions.

| Security Principal | IT Folder | Sales Folder |
|---|---|---|
| Administrators | Full Control | Full Control |
| SYSTEM | Full Control | Full Control |
| SG-IT-Staff | Modify | No Access |
| SG-Sales-Staff | No Access | Modify |

![IT NTFS Permissions](screenshots/21-it-ntfs-permissions.png)

![Sales NTFS Permissions](screenshots/22-sales-ntfs-permissions.png)

### SMB Share Permissions

I configured network share permissions to support departmental access.

![IT Share Permissions](screenshots/23-it-share-permissions.png)

![Sales Share Permissions](screenshots/24-sales-share-permissions.png)

The shared folders were accessible through the following network paths:

```text
\\RIVERA-DC01\IT
\\RIVERA-DC01\Sales
```

![Network Shares](screenshots/25-network-shares.png)

## 9. Security Testing and Validation

I tested departmental access from the Windows 11 workstation using separate domain user accounts.

| Test | Expected Result | Actual Result |
|---|---|---|
| IT user accesses IT folder | Allowed | PASS |
| IT user creates a file | Allowed | PASS |
| IT user accesses Sales folder | Denied | PASS |
| Sales user accesses Sales folder | Allowed | PASS |
| Sales user creates a file | Allowed | PASS |
| Sales user accesses IT folder | Denied | PASS |
| Sales user opens Control Panel | Denied | PASS |
| IT user opens Control Panel | Allowed | PASS |

### IT Department — Authorized Access

![IT File Creation](screenshots/26-it-access-success.png)

### IT Department — Unauthorized Access Denied

![Sales Access Denied](screenshots/27-sales-access-denied.png)

### Sales Department — Authorized Access

![Sales File Creation](screenshots/28-sales-access-success.png)

### Sales Department — Unauthorized Access Denied

![IT Access Denied](screenshots/29-it-access-denied.png)

## 10. Troubleshooting

During testing, I investigated network connectivity and confirmed that internet access was not required for communication between the domain controller and client workstation.

I used Windows networking commands, domain authentication checks, Group Policy results, and permission testing to verify that the local enterprise environment was functioning correctly.

## Skills Demonstrated

- Windows Server installation and administration
- Active Directory administration
- Domain controller deployment
- IPv4 and DNS configuration
- Organizational unit management
- User account management
- Security group administration
- Windows workstation domain integration
- Group Policy implementation and verification
- NTFS and SMB permissions
- Role-based access control
- Principle of least privilege
- Network troubleshooting
- Technical documentation

## Project Outcome

Successfully implemented a simulated enterprise IT environment with centralized authentication, departmental security policies, and controlled access to shared network resources.

This hands-on project strengthened my understanding of enterprise IT infrastructure and practical system administration.

## Future Improvements

- Automated network drive mapping through Group Policy
- PowerShell user provisioning
- Account lockout and password policy configuration
- DHCP server deployment
- Help desk ticketing simulation
- Windows Event Viewer and security auditing

## Author

Jonathan Rivera

IT Support | Active Directory | Windows Administration
