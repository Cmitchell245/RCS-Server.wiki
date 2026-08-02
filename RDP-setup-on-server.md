# Secure Windows Server RDP Setup (Home Network)

This guide explains how to enable and secure **Remote Desktop Protocol (RDP)** on Windows Server in a home or private network environment.

The goal is to allow remote administration while reducing the risk of unauthorized access.


<img width="686" height="386" alt="image" src="https://github.com/user-attachments/assets/a5a02ee0-9050-4c2d-9b7e-2989613c753d" />


---

# Overview

Remote Desktop allows you to manage your Windows Server from another computer.

Secure setup:

```text
Your PC
   |
   | RDP + Network Level Authentication
   |
Windows Server
   |
   |
Private Home Network
```

This guide assumes:

* The server is inside your home network
* RDP is not exposed directly to the internet
* Windows Firewall is enabled

---

# Requirements

* Windows Server 2019 / 2022 / 2025
* Administrator access
* Private network connection
* A second Windows computer for testing RDP

---

# Step 1: Enable Remote Desktop

On the Windows Server:

Open:

```
Settings
→ Server Management
→ Remote Desktop
```

<img width="545" height="366" alt="image" src="https://github.com/user-attachments/assets/e9a2df6a-3b50-49a3-90ab-27d6f08ddf83" />

Enable:

```
Remote Desktop: Enabled
```

Confirm the warning.


---

# Step 2: Enable Network Level Authentication (NLA)

Enable:

```
Allow connections only from computers running Remote Desktop with Network Level Authentication
```

NLA improves security by requiring authentication before creating the remote desktop session.

Benefits:

* Reduces unnecessary session creation
* Helps protect against some RDP attacks
* Requires authentication before desktop access

---

# Step 3: Verify Windows Firewall Rules

Open:

```
Windows Defender Firewall with Advanced Security
```

Go to:

```
Inbound Rules
```

Find:

```
Remote Desktop - User Mode (TCP-In)
```

<img width="377" height="59" alt="image" src="https://github.com/user-attachments/assets/f6bc0e1d-90b6-4d0f-81b7-39e05c740aab" />

Disable Shadow RDP and UDP if you would like.


Recommended settings:

<img width="419" height="511" alt="image" src="https://github.com/user-attachments/assets/e8dcbb15-38ab-4927-883c-4c5b90dfd510" />


Allow:

```
Private Networks
```

Avoid:

```
Public Networks
```

---

# Step 4: Confirm RDP Is Not Publicly Exposed

Your router should NOT have:

```
TCP 3389 → Windows Server
```

port forwarding enabled.

Unsafe:

```
Internet
   |
   |
Port 3389
   |
Windows Server
```

Recommended:

```
Internet
   |
Router Firewall
   |
Home Network
   |
Windows Server
```

---

# Step 5: Create a Dedicated User Account

Avoid using the built-in Administrator account for daily remote access.

Create a new account:

```
Settings
→ Accounts
→ Other Users
```

Add the user to:

```
Remote Desktop Users
```

Group:

```
Computer Management
→ Local Users and Groups
→ Groups
→ Remote Desktop Users
```

---

# Step 6: Use Strong Passwords

RDP accounts should have:

* Long passwords
* Unique passwords
* No reused credentials

Recommended:

```
12+ characters
Uppercase
Lowercase
Numbers
Symbols
```

---

# Step 7: Enable Account Lockout Protection

Open:

```
Local Security Policy
```

Navigate:

```
Account Policies
→ Account Lockout Policy
```

Recommended:

```
Account lockout threshold:
5 attempts

Account lockout duration:
15 minutes
```

This reduces password guessing attacks.

---

# Step 8: Keep Windows Updated

Enable automatic updates:

```
Settings
→ Windows Update
```

Install:

* Security updates
* Cumulative updates
* Driver updates when needed

---

# Step 9: Connect Using RDP

From another Windows computer:

Press:

```
Windows Key + R
```

Type:

```
mstsc
```

Enter the server IP:

Example:

```
192.168.1.50
```

Login with your authorized account.

---

# Optional: Find Server IP Address

On the server:

Open Command Prompt:

```cmd
ipconfig
```

Example:

```
IPv4 Address . . . . . : 192.168.1.50
```

Use this address for RDP.

---

# Remote Access Outside Your Home

Do not expose RDP directly to the internet.

Avoid:

```
Internet
   |
Port 3389
   |
Windows Server
```

Better options:

* VPN
* Remote Desktop Gateway
* Tailscale
* WireGuard

Secure design:

```
Remote Computer
       |
       |
      VPN
       |
       |
 Home Network
       |
       |
 Windows Server
       |
       |
    RDP + NLA
```

---

# Security Checklist

*  RDP enabled
*  Network Level Authentication enabled
*  Windows Firewall enabled
*  No port forwarding for 3389
*  Strong passwords
*  Limited RDP users
*  Account lockout enabled
*  Windows updates installed



---

# Troubleshooting

## Cannot Connect

Check:

* Server is powered on
* Correct IP address
* RDP enabled
* Firewall allows RDP
* User has permission

---

## Connection Works Locally But Not Remotely

This is expected if:

* No VPN exists
* No Remote Desktop Gateway exists
* Port forwarding is not configured

This is safer than exposing RDP.

---

# EXAMPLE OF WHAT RDP LOOKS LIKE WHEN WORKING

<img width="460" height="623" alt="image" src="https://github.com/user-attachments/assets/e17037a7-4b24-4ebc-b39c-81c946f30e91" />

***

# Project Purpose

This documentation demonstrates a secure basic Windows Server RDP deployment for a home lab environment.

***

# RDP Firewall Profile Configuration

## Issue

RDP stopped working after disabling the Public profile because Windows identified the network as Public instead of Private.

## Solution

Check the current network profile:

```powershell
Get-NetConnectionProfile
```

If the network is trusted, change it to Private:

```powershell
Set-NetConnectionProfile -NetworkCategory Private
```

Verify:

```powershell
Get-NetConnectionProfile
```
<img width="402" height="178" alt="image" src="https://github.com/user-attachments/assets/f72cd4b3-c468-4ff5-a6bd-1ffca6c58182" />

***

# NOTE: UDP 3389 is optional for improved RDP performance.

## Security Notes

* Keep Windows Firewall enabled.
* Do not allow RDP on Public networks.
* Do not expose TCP 3389 directly to the internet.
* Use Private profile for trusted home or business networks.

## Troubleshooting

Check:

```powershell
Get-NetConnectionProfile
```

Confirm:

```text
Desktop:
NetworkCategory: Private

Server:
NetworkCategory: Private
```

Verify RDP is listening:

```powershell
netstat -an | findstr 3389
```

<img width="538" height="46" alt="image" src="https://github.com/user-attachments/assets/397487d9-5e20-4393-843c-d0db08e85a71" />

You should see TCP 0.0.0.0:3389 
