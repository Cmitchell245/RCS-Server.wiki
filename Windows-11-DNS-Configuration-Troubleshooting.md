# Windows 11 DNS Configuration

## Steps

* First, open **Command Prompt**
* Run:

```cmd
ipconfig /all
```

* Find the network adapter you are using
* Check that your IPv4 settings are correct

```text
IPv4 Address:     Your Windows 11 IP
Subnet Mask:      Your subnet mask
Default Gateway:  Your router IP
DNS Server:       Your Windows Server IP
```

* The **Default Gateway** should be the IP address of your router
* The **DNS Server** should be the IP address of your Windows Server

---

# DNS Configuration

* The Windows 11 workstation needs to use the Windows Server as its DNS server
* Set the Windows 11 workstation's **Preferred DNS Server** to the IP address of your Windows Server
* Do not use the router's IP address as the DNS server for the Active Directory workstation

---

# Testing DNS

* After changing the DNS settings, open **Command Prompt**
* Run:

```cmd
ipconfig /flushdns
```

* Then test the domain:

```cmd
nslookup server.local
```

* You can also test it with:

```cmd
ping server.local
```

* If everything is configured correctly, the domain should resolve to the Windows Server

---

# Troubleshooting

If you receive:

```text
*** UnKnown can't find server: Non-existent domain
```

* Check that the Windows 11 workstation is using the Windows Server for DNS
* Check that **DNS Server** is installed and running on the Windows Server
* Check that **Active Directory Domain Services** is installed
* Check that the **server.local** DNS zone exists
* Flush the DNS cache again:

```cmd
ipconfig /flushdns
```

* Test the domain again:

```cmd
nslookup server.local
```

