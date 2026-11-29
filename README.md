# active-directory-home-lab

1. Project Overview
2. Architecture Diagram
3. Screenshots
4. Installation Steps
5. Networking Configuration
6. Active Directory Setup
7. Domain Join Process
8. Lessons Learned

active-directory-home-lab
│
├── README.md
├── screenshots
│   ├── dc01-installed.png
│   ├── ad-ds-installed.png
│   ├── domain-created.png
│   ├── client-domain-join.png
│   └── successful-login.png
│
└── diagrams
    └── architecture.png
	
Here is my GitHub repository with screenshots,
network diagrams, installation documentation,
and troubleshooting notes.

What I have done so far:

--Built a home lab using Oracle VirtualBox to gain hands-on experience with Active Directory and Windows administration.
--Created a Windows Server 2022 Domain Controller (DC01) virtual machine.
--Installed and configured Active Directory Domain Services (AD DS).
--Promoted the server to a Domain Controller and created the lab.local domain.
--Configured DNS services for domain name resolution.
--Created and configured NAT and Host-Only network adapters in VirtualBox.
--Troubleshot VM storage, network adapter, and Windows installation issues.
--Built a Windows 10 client (CLIENT01) virtual machine.
--Configured networking between Windows Server and Windows 10 client machines.
--Verified network connectivity using ping, ipconfig, and nslookup.
--Configured CLIENT01 to use the Domain Controller as its DNS server.
--Successfully joined CLIENT01 to the lab.local Active Directory domain.
--Gained practical experience with Windows Server, DNS, Active Directory, virtualisation, and client-server networking.

////////////////////------------------\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\

Active Directory Home Lab | VirtualBox, Windows Server 2022, Windows 10, DNS, Active Directory
• Designed and deployed a virtual enterprise environment using Oracle VirtualBox. 
• Installed and configured Windows Server 2022 as a Domain Controller. 
• Implemented Active Directory Domain Services (AD DS) and created the lab.local domain. 
• Configured DNS services and client name resolution. 
• Built and configured a Windows 10 client machine and joined it to the Active Directory domain. 
• Configured and troubleshot NAT and Host-Only networking between virtual machines. 
• Performed connectivity testing and DNS troubleshooting using ipconfig, ping, and nslookup. 
• Developed practical skills in Windows administration, identity management, authentication, and client-server infrastructure.

=======================27/11/2026=============
✅ Built an Active Directory lab
 ✅ Joined CLIENT01 to the domain
 ✅ Created a GitHub repository
 ✅ Pushed your work to GitHub
