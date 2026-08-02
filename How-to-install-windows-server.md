# Install the Correct Version

## Windows Server 2025 Installation

Follow these steps to download and create the Windows Server 2025 installation media.

### 1. Download Windows Server 2025 Evaluation

Download Windows Server 2025 Evaluation from Microsoft's official website:

https://www.microsoft.com/en-us/evalcenter/download-windows-server-2025

### 2. Create a Bootable USB Drive

Install Rufus to create the Windows Server installation USB:

https://rufus.ie/

### 3. Rufus Configuration

When creating the USB installer, make sure the following option is **unchecked**:

- Remove requirement for 4GB+ RAM, Secure Boot, and TPM 2.0

Disabling this option can cause Security violation error during installation. 

<img width="675" height="271" alt="image" src="https://github.com/user-attachments/assets/410bb109-ac75-44ec-b74f-8cc912e22d71" />


### Optional

You can enable:

- Remove requirement for an online Microsoft account

This allows creating a local administrator account during installation.

### Next Steps

After creating the USB installer:

1. Boot the server system from the USB drive.
2. Install Windows Server 2025.
3. Configure initial settings.
4. Prepare the server for Active Directory, DNS, and Group Policy deployment.