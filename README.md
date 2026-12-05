# Azure-Identity-and-Access-Management-
# Azure Identity and Access Management (IAM) Project

## 1. Project Overview

This project demonstrates the implementation of basic Identity and Access Management (IAM) controls using Microsoft Azure and Microsoft Entra ID.

The project simulates how an organization manages employee identities, organizes users into groups, delegates administrative permissions, and applies identity security controls.

## 2. Tools Used

- Microsoft Azure
- Microsoft Entra ID
- Microsoft Entra Authentication Methods
- Microsoft Authenticator
- Role-Based Access Control (RBAC)

## 3. Project Implementation

### Step 1: Microsoft Entra ID Setup
- Created an Azure account and accessed Microsoft Entra ID.
- Established access to the Entra tenant.
- Confirmed the administrator account had the Global Administrator role.

### Step 2: User Management
Created two test user accounts to represent employees:

- John Smith
- Sarah Johnson

These accounts were used to demonstrate user management within the Entra directory.

### Step 3: Group Management
- Used the department/security group created in the project.
- Added John Smith and Sarah Johnson to the group.
- Verified that both users appeared in the group's membership list.

### Step 4: Role Assignment
- Worked with the User Administrator role.
- Reviewed and verified its assignment to the test user.

This demonstrates administrative role delegation in Microsoft Entra ID.

### Step 5: Security Defaults
- Enabled Security Defaults in Microsoft Entra ID.
- Verified that the setting showed as Enabled.

Security Defaults provides baseline identity protection, including MFA requirements.

### Step 6: Authentication Methods Policy
Reviewed the authentication methods available in Microsoft Entra ID.

The following methods were enabled for all users:
- Passkey (FIDO2)
- Microsoft Authenticator
- Temporary Access Pass
- Software OATH tokens
- Password
- Email OTP

The following methods were disabled:
- SMS
- Hardware OATH tokens
- Voice call
- Certificate-based authentication
- Verified ID
- QR code

Microsoft Authenticator was confirmed as enabled for all users.

## 4. Security Concepts Demonstrated

**Identity Management:** Creating and managing user identities.

**Group-Based Access Management:** Organizing users into groups for easier administration.

**Role-Based Access Control (RBAC):** Assigning administrative permissions through predefined roles.

**Least Privilege:** Understanding the importance of limiting permissions to what users need.

**Multifactor Authentication (MFA):** Using additional authentication factors to strengthen account security.

**Security Defaults:** Applying baseline identity security protections.

## 5. Project Evidence

Screenshots captured during the project include:

- Entra ID user directory.
- Department/security group membership.
- User Administrator role assignment.
- Security Defaults enabled.
- Authentication Methods policy.


## 6. Key Learnings

Through this hands-on project, I gained practical experience in:

- Managing identities in Microsoft Entra ID.
- Creating and managing user accounts.
- Organizing users through groups.
- Understanding RBAC and administrative role delegation.
- Applying least-privilege principles.
- Configuring baseline identity security controls.
- Understanding authentication methods and MFA.

## 7. Conclusion

This project provided practical exposure to cloud-based Identity and Access Management using Microsoft Entra ID.

It strengthened my understanding of identity security, access management, administrative privileges, and authentication controls in a cloud environment.

**Project Type:** Hands-on Cloud Security Lab  
**Platform:** Microsoft Azure / Microsoft Entra ID  
**Focus Area:** Identity and Access Management (IAM)
