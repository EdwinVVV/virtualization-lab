# Active Directory Setup

## Objective
Promote Windows Server to a Domain Controller and configure core infrastructure services.

## Steps Performed
1. Installed Windows Server
2. Assigned static IP address
3. Installed Active Directory Domain Services (AD DS) role
4. Promoted server to Domain Controller
5. Created new forest: homelab.local
6. Installed DNS during promotion

## Post-Installation Configuration
- Created Organizational Units (OUs)
- Created test user accounts
- Configured basic Group Policy settings
- Verified DNS resolution using nslookup

## Validation Tests
- Joined Windows client machine to domain
- Logged in with domain user
- Verified authentication and policy application

## Lessons Learned
- Static IP must be configured before promotion
- DNS configuration is critical
- Always snapshot before major changes

## Lab Environment Details

- Environment Type: Isolated home lab
- Internet Access: NAT configuration
- Snapshot Taken: Yes (prior to domain promotion)
  
