# Install the Correct Version

## Windows Server 2025 Installation

Follow these steps to download and create the Windows Server 2025 installation media.

---

## 1. Download Windows Server 2025 Evaluation

Download Windows Server 2025 Evaluation from Microsoft's official website:

https://www.microsoft.com/en-us/evalcenter/download-windows-server-2025

---

## 2. Create a Bootable USB Drive

Install Rufus to create the Windows Server installation USB:

https://rufus.ie/

---

## 3. Rufus Configuration

When creating the USB installer, make sure the following option is **unchecked**:

- Remove requirement for 4GB+ RAM, Secure Boot, and TPM 2.0

Using bypass options may cause compatibility issues or unsupported installation configurations.

<img width="675" height="271" alt="image" src="https://github.com/user-attachments/assets/410bb109-ac75-44ec-b74f-8cc912e22d71" />

Recommended Rufus settings:

- **Partition scheme:** GPT
- **Target system:** UEFI (non-CSM)
- **File system:** NTFS (if selected automatically by Rufus)

---

# WHAT TO DO IF YOU FACE A SECURITY VALIDATION OR INTERNAL ERROR

If you receive a **Security Validation** or **Internal Error** during installation, try the following:

### Disable Secure Boot temporarily in your BIOS/UEFI

<img width="600" height="195" alt="image" src="https://github.com/user-attachments/assets/650276f5-0e64-47a7-beed-6fda0d66b17e" />

After installation, you can attempt to re-enable Secure Boot if your hardware supports it.

---

## Optional

You can enable:

- Remove requirement for an online Microsoft account

This allows you to create a local administrator account during installation.

---

# Next Steps

After creating the USB installer:

1. Boot the target computer from the USB drive.
2. Install Windows Server 2025.
3. Configure the initial server settings.
4. Install required drivers if needed.
5. Prepare the server for Active Directory, DNS, and Group Policy deployment.

---

# Alternative: Virtual Machine Installation

For testing or lab environments, Windows Server 2025 can also be installed as a virtual machine.

Recommended VM settings:

- **CPU:** 2–4 virtual processors
- **RAM:** 4GB minimum (8GB recommended)
- **Storage:** 60GB+ virtual disk
- **Firmware:** UEFI
- **TPM:** Enable virtual TPM if supported

A virtual machine is recommended for testing because it allows snapshots, easy recovery, and avoids modifying your main operating system.

---
# ONCE YOU ARE ON THE BOOT SECTOR YOU CAN CHOOSE THE FOLLOWING:

### Windows Server 2025 Standard Evaluation
Recommended for most labs and learning environments.

Choose Standard if you want to test:

- Active Directory Domain Services (AD DS)
- DNS
- DHCP
- File Server
- IIS/Web Server
- Group Policy

### Windows Server 2025 Datacenter Evaluation
Choose Datacenter if you want to test advanced features such as:

- Large-scale virtualization
- Hyper-V environments
- Software-defined networking
- Storage Spaces Direct
- Advanced datacenter features

For a home lab, testing, or learning environment:

✅ **Recommended: Windows Server 2025 Standard Evaluation with Desktop Experience**

Avoid Server Core unless you specifically want a command-line-only server environment.
