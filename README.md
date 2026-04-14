# Active-Directory-Windows-Server
Active Directory setup with domain controller, OUs, users, groups, GPO and firewall configuration.
# Active Directory Implementation in Windows Server

## 👤 Author
Bhawanpreet Singh

## 📌 Project Overview
This project demonstrates the implementation of Active Directory Domain Services (AD DS) in a Windows Server environment.

The setup includes domain controller configuration, organizational unit (OU) structure, user and group management, Group Policy Object (GPO) implementation, and firewall configuration.

## 🎯 Objective
To implement centralized authentication, security policies, and user management in a simulated enterprise environment.

## 🛠️ Tools & Technologies
- Windows Server
- Active Directory Domain Services (AD DS)
- Group Policy Management
- Windows Defender Firewall

## ⚙️ Implementation Steps

1. Installed AD DS role using Server Manager  
2. Promoted server to Domain Controller (`company.local`)  
3. Created Organizational Units (HR, IT, Sales)  
4. Created users and assigned to respective OUs  
5. Created security group (HR-Team)  
6. Applied Group Policy (Password Policy)  
7. Configured firewall rules  
8. Verified domain login from client machine  

## 📸 Screenshots

### AD Installation
![AD](screenshots/01-ad-install.png)

### Domain Setup
![Domain](screenshots/02-domain-setup.png)

### Prerequisite Check
![Check](screenshots/03-prerequisite.png)

### Domain View
![Domain View](screenshots/04-domain-view.png)

### OU Structure
![OU](screenshots/05-ou-structure.png)

### Users
![Users](screenshots/06-users.png)

### Group Configuration
![Group](screenshots/07-group.png)

### GPO
![GPO](screenshots/08-gpo.png)

### GPO Settings
![GPO Settings](screenshots/09-gpo-settings.png)

### Firewall
![Firewall](screenshots/10-firewall.png)

### Domain Login
![Login](screenshots/11-domain-login.png)

## ✅ Outcome
Successfully implemented a centralized identity management system with enforced security policies and structured user management.

## 💡 Key Learnings
- Domain controller setup  
- OU-based organization  
- Group-based access control  
- GPO implementation  
- Enterprise-level authentication flow  
