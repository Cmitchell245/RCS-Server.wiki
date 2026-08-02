# Installing Ubuntu on Hyper-V (With VM)

This guide explains how to install Ubuntu Linux on Microsoft Hyper-V using an Ubuntu ISO file. No USB drive or Rufus is required.

## Requirements

* Windows 10/11 Pro, Enterprise, or Education
* Hyper-V enabled
* Ubuntu ISO file
* Minimum hardware:

  * 4GB RAM available
  * 2 CPU cores recommended
  * 25GB+ storage space

---

# Step 1: Download Ubuntu ISO

1. Visit the official Ubuntu download page:

https://ubuntu.com/download/desktop

2. Download the latest Ubuntu Desktop ISO.
3. Save the ISO file locally.

Example:

```
ubuntu-24.04-desktop-amd64.iso
```

---

# Step 2: Enable Hyper-V

Open **PowerShell as Administrator**:

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
```

Restart Windows.

You can also enable it through:

```
Control Panel
→ Programs
→ Turn Windows Features On or Off
→ Enable Hyper-V
```

Enable:

* Hyper-V Management Tools
* Hyper-V Platform

---

# Step 3: Create a Virtual Machine

Open:

```
Hyper-V Manager
```

Select your computer.

Choose:

```
Action
→ New
→ Virtual Machine
```

---

## Configure Virtual Machine

### Name

Example:

```
Ubuntu-24.04
```

---

### Generation

Select:

```
Generation 2
```

Generation 2 provides:

* UEFI firmware
* Better security
* Improved compatibility

---

### Memory

Recommended:

```
4096 MB RAM
```

Enable:

```
Use Dynamic Memory
```

---

### Network

Select:

```
Default Switch
```

This provides internet access through Windows.

---

### Virtual Hard Disk

Create a new disk:

Recommended:

```
Size: 40GB+
Format: VHDX
```

---

### Installation Media

Select:

```
Install an operating system from a bootable CD/DVD-ROM
```

Choose:

```
Image file (.iso)
```

Browse to your Ubuntu ISO.

Example:

```
C:\Users\YourName\Downloads\ubuntu-24.04-desktop-amd64.iso
```

Click:

```
Finish
```

---

# Step 4: Configure VM Settings

Before starting the VM:

Right-click the VM:

```
Settings
```

## Processor

Set:

```
2-4 Virtual Processors
```

---

## Security

For Ubuntu:

Enable:

```
Secure Boot
```

Change template to:

```
Microsoft UEFI Certificate Authority
```

---

# Step 5: Install Ubuntu

Start the VM:

```
Hyper-V Manager
→ Ubuntu VM
→ Connect
→ Start
```

Ubuntu installer will appear.

Choose:

```
Install Ubuntu
```

Follow the setup wizard:

1. Select keyboard layout
2. Connect to network
3. Choose installation type
4. Create your user account
5. Begin installation

When complete:

```
Restart Now
```

Remove the ISO when prompted.

---

# Step 6: Update Ubuntu

Open Terminal:

```bash
sudo apt update
sudo apt upgrade -y
```

---

# Step 7: Install Hyper-V Integration Tools

Install Linux integration packages:

```bash
sudo apt install linux-tools-virtual linux-cloud-tools-virtual -y
```

Install remote desktop support:

```bash
sudo apt install xrdp -y
```

Enable XRDP:

```bash
sudo systemctl enable xrdp
sudo systemctl start xrdp
```

---

# Troubleshooting

## Ubuntu Does Not Boot

Check:

```
VM Settings
→ Security
→ Secure Boot
```

Use:

```
Microsoft UEFI Certificate Authority
```

---

## Black Screen During Installation

Try disabling Secure Boot temporarily:

```
VM Settings
→ Security
→ Disable Secure Boot
```

---

## Network Problems

Verify:

```
Network Adapter
→ Default Switch
```

is selected.

---

# Project Overview

This repository demonstrates:

* Installing Ubuntu on Hyper-V
* Using ISO-based installation
* Configuring a Generation 2 VM
* Setting up Ubuntu integration tools

No USB drive or Rufus is required.

---

## License

MIT License
