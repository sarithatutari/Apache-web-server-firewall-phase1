CYBERSECURITY PRACTICAL PROJECTS – LINUX

A collection of hands-on cybersecurity projects focused on Linux administration, web server configuration, network reconnaissance, log analysis, and firewall-based defense.

---

PROJECT 1: APACHE WEB SERVER INSTALLATION AND FIREWALL CONFIGURATION

Project Overview

This project demonstrates Apache web server installation, webpage hosting, client-server communication, access log monitoring, and firewall configuration using Kali Linux.

Environment and Tools

- Kali Linux
- Windows
- Apache HTTP Server
- UFW Firewall

Implementation

1. Apache Web Server Installation

- Installed and started Apache HTTP Server.
- Created a webpage in "/var/www/html".
- Used "index.html" as the main webpage file.

2. Webpage Hosting and Client Access

- Hosted a custom webpage on the Apache server.
- Accessed the webpage from another Windows system using the server IP address.
- Verified client-server communication through HTTP.

3. Apache Access Log Monitoring

Log Location:
"/var/log/apache2/access.log"

Command:

tail -f /var/log/apache2/access.log

4. Firewall Configuration Using UFW

Configured firewall rules for HTTP and HTTPS traffic.

sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw status numbered

Learning Outcomes

- Apache web server installation
- Webpage hosting
- Client-server communication
- Linux log monitoring
- Firewall configuration

---

PROJECT 2: ATTACK SIMULATION, LOG ANALYSIS AND FIREWALL-BASED DEFENSE

Project Overview

This project demonstrates a controlled Red Team vs Blue Team cybersecurity exercise in an isolated virtual lab environment.

The objective was to simulate suspicious web traffic, analyze Apache logs, identify the source of suspicious requests, and implement firewall-based defense.

Lab Architecture

Machine| Role
Kali Linux| Red Team / Attacker
Linux Lite| Web Server
Linux Mint| Legitimate Client

Tools Used

- Kali Linux
- Linux Lite
- Linux Mint
- Nmap
- Apache Web Server
- UFW Firewall
- curl
- Apache Access Logs
- Oracle VirtualBox

Red Team Activities

1. Network Reconnaissance

Used Nmap to identify open ports and running services.

nmap -sV 192.168.0.127

2. Web Server Interaction

Accessed the Apache web server using curl.

curl http://192.168.0.127/

3. Suspicious Traffic Generation

Generated repeated requests to paths such as "/admin", creating multiple entries in the Apache access log.

Blue Team Activities

1. Apache Service Monitoring

Checked the Apache web server service status.

2. Apache Log Analysis

Monitored access logs to identify suspicious requests.

sudo tail -f /var/log/apache2/access.log

3. Attacker Identification

Identified repeated suspicious requests to the "/admin" path from the attacker IP address recorded in the project report.

4. Firewall-Based Mitigation

Used UFW firewall rules to block the identified attacker IP address.

Before and After Verification

Test| Before Mitigation| After Mitigation
Red Team to Web Server| Accessible| Blocked
Legitimate Client to Web Server| Accessible| Accessible
Apache Web Server| Running| Running
Suspicious Traffic| Generated| Mitigated
Firewall| Initial State| Attacker Blocked

Learning Outcomes

- Network reconnaissance
- Nmap service detection
- Web server monitoring
- Apache access log analysis
- Suspicious activity identification
- Attacker IP identification
- UFW firewall configuration
- Red Team and Blue Team security workflow

---

OVERALL TECHNICAL SKILLS DEMONSTRATED

- Linux Administration
- Networking Fundamentals
- Apache Web Server Configuration
- Nmap
- Log Monitoring and Analysis
- Firewall Configuration
- Network Reconnaissance
- Basic Incident Detection and Response

PROJECT DOCUMENTATION

Detailed project reports containing practical implementation steps and screenshots are available in the PDF files uploaded to this repository.

Project 1: "apache phase 1.pdf"

Project 2: "linux_phase2_project.pdf"

CONCLUSION

These practical projects provided hands-on experience in Linux administration, web server configuration, network reconnaissance, log analysis, and firewall-based defense. They helped develop practical understanding of cybersecurity monitoring, suspicious activity investigation, and basic security mitigation techniques.
