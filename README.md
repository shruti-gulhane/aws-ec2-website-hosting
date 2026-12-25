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
  
## 📸 Project Screenshots
<img width="1868" height="795" alt="Screenshot 2026-12-26 043642" src="https://github.com/user-attachments/assets/6a863059-dcb6-45a2-9e19-a4a2badb83ae" />
<img width="1905" height="847" alt="Screenshot 2026-12-26 043843" src="https://github.com/user-attachments/assets/e3e54d0e-f09d-47f3-ba09-4a64e1d0bf9f" />
<img width="1912" height="842" alt="Screenshot 2026-12-26 043924" src="https://github.com/user-attachments/assets/f27674fe-dc2a-428d-b728-909c2efe3659" />
<img width="1907" height="912" alt="Screenshot 2026-12-26 050635" src="https://github.com/user-attachments/assets/ecf9c9e4-561c-4797-8054-abb65e71f05a" />



