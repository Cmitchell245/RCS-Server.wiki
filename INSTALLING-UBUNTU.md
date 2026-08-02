# Installing Ubuntu on Hyper-V Using Rufus

This guide explains how to create an Ubuntu installation USB using **Rufus** and install Ubuntu as a virtual machine using **Microsoft Hyper-V**.

## Requirements

* Windows 10/11 Pro, Enterprise, or Education
* Hyper-V enabled
* USB drive (8GB or larger)
* Ubuntu ISO file
* Rufus USB creation tool
* At least:

  * 4GB RAM available for the VM
  * 25GB free storage space

## Step 1: Download Ubuntu ISO

1. Go to the official Ubuntu website:
   https://ubuntu.com/download/desktop
2. Download the latest Ubuntu Desktop ISO file.
3. Save the ISO file somewhere easy to find.

## Step 2: Download Rufus

1. Download Rufus from:
   https://rufus.ie/
2. Open Rufus.
3. Insert your USB flash drive.

## Step 3: Create Ubuntu Bootable USB with Rufus

In Rufus:

1. Select your USB device.

2. Click **SELECT**.

3. Choose the Ubuntu ISO file.

4. Set:

   * **Partition scheme:** GPT
   * **Target system:** UEFI
   * **File system:** FAT32

5. Click **START**.

6. When prompted:

   * Choose **ISO Image mode**.
   * Allow Rufus to write the Ubuntu image.

7. Wait until Rufus finishes.

> Note: The USB created by Rufus is normally used for physical computer installation. For Hyper-V, the Ubuntu ISO can also be mounted directly without using the USB. Rufus is included here for creating installation media and testing boot media.

---

# Step 4: Enable Hyper-V

Open PowerShell as Administrator:

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
```

Restart your computer.

You can also enable Hyper-V through:

1. Open **Turn Windows Features On or Off**
2. Check:

   * Hyper-V
   * Hyper-V Management Tools
   * Hyper-V Platform
3. Restart Windows.

---

# Step 5: Create an Ubuntu Virtual Machine

1. Open **Hyper-V Manager**.
2. Select your computer.
3. Click:

```
Action → New → Virtual Machine
```

## VM Configuration

### Name

Example:

```
Ubuntu-Desktop
```

### Generation

Choose:

```
Generation 2
```

### Memory

Recommended:

```
4096 MB
```

Enable:

```
Use Dynamic Memory
```

### Network

Select:

```
Default Switch
```

### Virtual Hard Disk

Create a new disk:

```
Size: 40GB or larger
```

### Installation Media

Choose:

```
Install an operating system from bootable CD/DVD-ROM
```

Select:

```
Ubuntu ISO file
```

Finish the wizard.

---

# Step 6: Install Ubuntu

1. Start the VM.
2. Click **Connect**.
3. Ubuntu installer will launch.
4. Select:

```
Install Ubuntu
```

5. Choose:

* Keyboard layout
* Normal installation
* Install third-party software (optional)

6. Select:

```
Erase disk and install Ubuntu
```

This only affects the Hyper-V virtual disk.

7. Create your user account.
8. Wait for installation to complete.
9. Restart the VM.

---

# Step 7: Improve Ubuntu on Hyper-V

After installation, update Ubuntu:

```bash
sudo apt update
sudo apt upgrade -y
```

Install useful Hyper-V integration tools:

```bash
sudo apt install linux-tools-virtual linux-cloud-tools-virtual -y
```

Enable enhanced session support:

```bash
sudo apt install xrdp -y
sudo systemctl enable xrdp
sudo systemctl start xrdp
```

---

# Troubleshooting

## Ubuntu Does Not Boot

Check:

* VM Generation is set to **Generation 2**
* Secure Boot template is:

```
Microsoft UEFI Certificate Authority
```

Path:

```
Hyper-V Manager
→ VM Settings
→ Security
→ Secure Boot
```

---

## No Internet Connection

Try:

```
Hyper-V Manager
→ Virtual Switch Manager
→ Default Switch
```

Reconnect the VM network adapter.

---

## Slow Performance

Increase:

* RAM
* CPU cores
* Virtual disk size

Recommended:

```
RAM: 8GB
CPU: 2-4 cores
Disk: 50GB+
```
