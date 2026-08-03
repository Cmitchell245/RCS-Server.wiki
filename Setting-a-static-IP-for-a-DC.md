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
```


***

# Important Troubleshooting

If your server is not connecting correctly or is not using the configured static IP address, the issue may be caused by an **IPv6 conflict**.

## Resolution

1. Open the **Network Connections** panel.
2. Right-click your network adapter and select **Properties**.
3. Uncheck **Internet Protocol Version 6 (TCP/IPv6)**.
4. Click **OK** to save the changes.

<p align="center">
  <img width="238" alt="Disable IPv6" src="https://github.com/user-attachments/assets/fe63ec62-486a-43aa-990d-5b2a43fcaee6">
</p>

> **Note:** In some environments, IPv6 can interfere with a static IPv4 configuration, preventing the server from communicating correctly. Disabling IPv6 resolves this issue in those cases.

**After disabling IPv6, your server should be able to connect using the configured static IP address.**