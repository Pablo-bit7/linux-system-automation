# Linux System Automation

Collection of Bash-based automation scripts for system configuration, process handling, and secure server setup.

---

## Overview

This repository contains a set of practical automation scripts designed to streamline common Linux system administration tasks.

The scripts focus on improving system security, reducing manual configuration, and enabling efficient management of server environments.

---

## Key Features

### 🔐 Firewall Hardening (UFW)
- Enforces default deny-all incoming traffic policy  
- Allows only essential ports (SSH, HTTP, HTTPS)  
- Provides a secure baseline for server environments  

---

### Port Forwarding & Traffic Redirection
- Configures iptables NAT rules  
- Redirects traffic between ports transparently  
- Useful for service migration without downtime  

---

### SSH Automation
- Automates RSA key pair generation  
- Configures secure remote access  
- Reduces manual onboarding steps for new servers  

---

### Process & Signal Handling
- Implements scripts that handle system signals (e.g. SIGTERM)  
- Ensures long-running processes continue execution safely  
- Demonstrates understanding of Linux process lifecycle  

---

### Secure File Transfer
- Automates file transfer using SSH/SCP  
- Enables secure movement of data between systems  

---

## Tech Stack

- **Bash (Shell Scripting)**  
- **Linux CLI Tools**  
- **UFW / iptables**  
- **OpenSSH**  

---

## Usage

1. Clone the repository  
2. Navigate to the desired script  
3. Run with appropriate permissions:

```bash
chmod +x script.sh
./script.sh
