# Hosting a Static Website on AWS EC2 (Windows Server)

## 📌 Project Overview
In this project, I launched a Windows Server EC2 instance on Amazon Web Services (AWS), configured Internet Information Services (IIS) as a web server, and successfully hosted a live static website.

## 🛠️ AWS Services & Tools Used
- *Amazon EC2:* Virtual server hosting (Windows Server AMI)
- *Security Groups:* Configured inbound firewall rules (HTTP Port 80 & RDP Port 3389)
- *IIS (Internet Information Services):* Web server configuration on Windows
- *RDP (Remote Desktop Protocol):* Secure remote connection to the EC2 instance

## 🚀 Steps Performed
1. *Launched EC2 Instance:* Created a Windows Server instance on AWS Free Tier and generated a .pem key pair.
2. *Configured Security Group:* Allowed inbound traffic on *Port 3389 (RDP)* for remote access and *Port 80 (HTTP)* for public web access.
3. *Connected via RDP:* Decrypted the Windows Administrator password using the .pem key and connected to the server via Remote Desktop.
4. *Installed Web Server (IIS):* Installed the Web Server (IIS) role using Windows Server Manager.
5. *Deployed Website:* Placed the website files (index.html) inside the C:\inetpub\wwwroot directory and verified the live site using the EC2 Public IPv4 address.

## 🎯 Key Learnings
- Understanding cloud virtual machines, key-pair authentication, and security group firewall rules.
- Setting up and managing a web server environment on Windows Server.
-
