
## Requirements

Before installing Windows Server or Windows 11 Pro, you will need:

* A USB flash drive (8GB or larger recommended)
* Windows Server ISO or Windows 11 ISO file
* A tool to create a bootable USB drive
* A computer capable of running Windows
* A valid product key or evaluation license

## Installation Steps

### 1. Download Windows ISO

Download the required ISO file from the official Microsoft website.

Windows Server:
https://www.microsoft.com/en-us/evalcenter/

Windows 11:
https://www.microsoft.com/software-download/windows11

For lab environments, Microsoft provides evaluation versions of Windows Server that can be used for testing and learning.

### 2. Create a Bootable USB Drive

The ISO file must be written to a USB drive so the computer can boot from the installation media.

Recommended tool:

https://rufus.ie/

Rufus can create a bootable Windows installation USB from the ISO file.

### 3. Prepare the Installation USB

1. Open Rufus
2. Select the USB drive
3. Select the Windows ISO file
4. Configure the partition settings if required
5. Start the process
6. Wait for the USB creation process to complete

Once finished, the USB drive is ready for installation.

## 4. Install Windows

1. Insert the USB drive into the target computer
2. Boot the computer from the USB drive
3. Select the Windows installation option
4. Configure language, keyboard, and installation settings
5. Select the appropriate drive for installation
6. Create the administrator account
7. Complete the initial Windows setup

## Post Installation Configuration

After installation, complete the following steps:

### Windows Server

* Configure a static IP address
* Install required server roles
* Configure Active Directory Domain Services (AD DS)
* Configure DNS
* Create users and security groups
* Configure Group Policy
* Enable remote management

### Windows 11 Pro

* Configure network settings
* Install required updates
* Join the Active Directory domain
* Test user authentication
* Apply Group Policy settings
* Install required applications

## Additional Resources

Microsoft Windows Server Evaluation Center:
https://www.microsoft.com/en-us/evalcenter/

Microsoft Windows 11 Download:
https://www.microsoft.com/software-download/windows11

This documentation provides the foundation for deploying Windows systems in a small business style environment and preparing them for centralized management through Active Directory.
