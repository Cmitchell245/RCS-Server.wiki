<html><body>
<!--StartFragment--><html><head></head><body><h1>Installing Ubuntu on a Physical PC (No Virtual Machine)</h1><p>This guide explains how to install Ubuntu directly on a computer without using Hyper-V or another virtual machine.</p><h2>Requirements</h2><ul><li><p>PC or laptop</p></li><li><p>USB flash drive (8GB or larger)</p></li><li><p>Ubuntu ISO file</p></li><li><p>Internet connection</p></li><li><p>Backup of important files</p></li></ul><p>Recommended hardware:</p><ul><li><p>4GB RAM minimum</p></li><li><p>25GB+ storage</p></li><li><p>64-bit processor</p></li></ul><hr><h1>Step 1: Download Ubuntu ISO</h1><p>Download Ubuntu Desktop:</p><p><a href="https://ubuntu.com/download/desktop">https://ubuntu.com/download/desktop</a></p><p>Example file:</p><pre><code>ubuntu-24.04-desktop-amd64.iso
</code></pre><hr><h1>Step 2: Create a Bootable USB</h1><p>You need to write the Ubuntu ISO to a USB drive.</p><p>Tools you can use:</p><ul><li><p>Rufus (Windows)</p></li><li><p>Balena Etcher</p></li><li><p>Ubuntu Startup Disk Creator</p></li></ul><p>Using Rufus:</p><ol><li><p>Insert USB drive.</p></li><li><p>Open Rufus.</p></li><li><p>Select the Ubuntu ISO.</p></li><li><p>Choose:</p></li></ol><pre><code>Partition Scheme: GPT
Target System: UEFI
File System: FAT32
</code></pre><ol start="5"><li><p>Click Start.</p></li><li><p>Wait until complete.</p></li></ol><hr><h1>Step 3: Boot From USB</h1><p>Restart the computer.</p><p>Open the boot menu.</p><p>Common keys:</p>
Manufacturer | Boot Key
-- | --
Dell | F12
HP | ESC or F9
Lenovo | F12
ASUS | F8
Acer | F12

<p>Select:</p><pre><code>UEFI USB Device
</code></pre><hr><h1>Step 4: Start Ubuntu Installer</h1><p>Ubuntu will load.</p><p>Choose:</p><pre><code>Try or Install Ubuntu
</code></pre><p>Then select:</p><pre><code>Install Ubuntu
</code></pre><hr><h1>Step 5: Installation Options</h1><p>Choose:</p><h2>Keyboard Layout</h2><p>Select your keyboard.</p><h2>Updates</h2><p>Recommended:</p><pre><code>Normal Installation
Install third-party software
</code></pre><hr><h1>Step 6: Disk Setup</h1><p>You have two main choices.</p><h2>Option 1: Replace Windows</h2><p>Choose:</p><pre><code>Erase disk and install Ubuntu
</code></pre><p>This removes everything.</p><hr><h2>Option 2: Dual Boot Windows + Ubuntu</h2><p>Choose:</p><pre><code>Install Ubuntu alongside Windows Boot Manager
</code></pre><p>Ubuntu installer will create partitions automatically.</p><hr><h1>Step 7: Create User Account</h1><p>Enter:</p><pre><code>Your name
Computer name
Username
Password
</code></pre><p>Continue installation.</p><hr><h1>Step 8: Restart Computer</h1><p>When installation finishes:</p><ol><li><p>Remove USB drive.</p></li><li><p>Restart the computer.</p></li><li><p>Boot into Ubuntu.</p></li></ol><hr><h1>Step 9: Update Ubuntu</h1><p>Open Terminal:</p><pre><code class="language-bash">sudo apt update
sudo apt upgrade -y
</code></pre><hr><h1>Step 10: Install Useful Applications</h1><p>Example:</p><pre><code class="language-bash">sudo apt install git curl vim htop -y
</code></pre><hr><h1>Hardware Drivers</h1><p>Open:</p><pre><code>Applications
→ Software &amp; Updates
→ Additional Drivers
</code></pre><p>Install recommended drivers for:</p><ul><li><p>NVIDIA graphics</p></li><li><p>Wi-Fi adapters</p></li><li><p>Bluetooth devices</p></li></ul><hr><h1>Troubleshooting</h1><h2>Ubuntu Does Not Boot</h2><p>Check BIOS settings:</p><p>Enable:</p><pre><code>UEFI Boot
</code></pre><p>Disable:</p><pre><code>Fast Boot
Secure Boot (if needed)
</code></pre><hr><h2>Wi-Fi Not Working</h2><p>Connect using Ethernet if possible:</p><pre><code class="language-bash">sudo apt update
sudo ubuntu-drivers autoinstall
</code></pre><hr><h2>Windows Disappeared After Install</h2><p>Repair GRUB:</p><p>Boot Ubuntu Live USB:</p><pre><code class="language-bash">sudo update-grub
</code></pre><hr><h1>Project Overview</h1><p>This repository demonstrates:</p><ul><li><p>Creating Ubuntu installation media</p></li><li><p>Booting a physical PC</p></li><li><p>Installing Ubuntu without virtualization</p></li><li><p>Configuring a fresh Ubuntu desktop</p></li></ul><p>No Hyper-V or virtual machine is used.</p><hr><h2>License</h2><p>MIT License</p></body></html><!--EndFragment-->
</body>
</html>