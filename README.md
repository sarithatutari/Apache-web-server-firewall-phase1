# Apache Web Server Installation and Firewall Configuration

## Project Overview
This project demonstrates Apache Web Server installation, webpage hosting, access log monitoring, and firewall configuration using Kali Linux.

## Environment
- Kali Linux
- Windows
- Apache HTTP Server
- UFW Firewall

## 1. Apache Web Server Installation
- Installed and started Apache HTTP Server.
- Created a webpage in /var/www/html.
- Main webpage file: index.html.

## 2. Webpage Hosting and Client Access
- Accessed the hosted webpage from another system using the server IP address.
- Verified client-server communication through HTTP.

## 3. Apache Access Log Monitoring
- Monitored Apache client requests.
- Log location: /var/log/apache2/access.log

Command:
tail -f /var/log/apache2/access.log

## 4. Firewall Configuration using UFW

Commands:

sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw status numbered

## 5. Learning Outcomes
- Apache web server installation
- Webpage hosting
- Client-server communication
- Access log monitoring
- Linux firewall configuration

## Project Documentation
Refer to apache phase 1.pdf for screenshots and detailed practical documentation.
