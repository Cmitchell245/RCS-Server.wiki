# STATIC IP Guide

If you are using **Windows Server 2025** and want to create a **Domain Controller**, you will need to configure a **static IP address**. Otherwise, you may receive an error when installing the required tools and roles:

<img width="778" height="554" alt="image" src="https://github.com/user-attachments/assets/a1bbc25e-2355-49cf-8939-24baea3d0921" />

***

# How to Configure a Static IP

1. Open **Control Panel**.
2. Go to **Network and Internet**.
3. Select the network adapter that is connected to your network.
4. Open **Properties**.
5. Select **Internet Protocol Version 4 (IPv4)**.

<img width="275" height="21" alt="image" src="https://github.com/user-attachments/assets/cc1fd364-2ab1-42f4-9a44-2c465c144bf5" />

6. Select **Use the following IP address**.

<img width="374" height="440" alt="image" src="https://github.com/user-attachments/assets/d799b2da-8f24-4c43-a947-2714b950849c" />

7. Enter your static IP address, subnet mask, default gateway, and DNS server.

## **Important Note**

If you use the wrong gateway, your IP configuration will not work. Make sure you run:

```cmd
ipconfig /all


***

# IMPORTANT TROUBLESHOOTING

I found that the server was not correctly connecting or picking up as a static IP. Upon further investigating I found that it is because IPV6 was causing a conflict between my static IP. 

Fix:

* Go back into the network panel and properties. 
* Disable IPV6 

<img width="238" height="26" alt="image" src="https://github.com/user-attachments/assets/fe63ec62-486a-43aa-990d-5b2a43fcaee6" />


**This should resolve your problem!**