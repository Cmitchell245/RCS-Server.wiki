# Find the Switch's IP Address

* Find the MAC address on the switch. There should be a sticker with the MAC address.

<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/23272365-b5bb-4d44-ad70-ad37b1b3d70d" />

* Install Advanced IP Scanner.
* Use this website to do so: https://www.advanced-ip-scanner.com/
* Next, find your IP address.
* To do so, type this:

```cmd
ipconfig /all
```

* This is so that you can scan for the correct IP address that DHCP is assigning to your switch.

* Example:

<img width="653" height="425" alt="image" src="https://github.com/user-attachments/assets/3fe5d40b-2557-4b33-a8ad-4f0bb6ce3673" />

---

# Faster Scan

* You will notice that it is a bit slow when searching for the IP ranges.
* To fix this, go to **Settings → Options → Performance**.
* This will use a lot of CPU resources, so use it at your own risk.
* Here is an example:

<img width="538" height="204" alt="image" src="https://github.com/user-attachments/assets/d36789d7-79b3-4d92-8314-2fe2cf171877" />

---

# Configure Switch

* Now that you have the IP address, you should find the website or management interface used to configure this switch.
* Once you are in, research what the default credentials are.
* Now that you are in the switch configuration hub, make sure to change your password to something **12–20 characters long**.
* This is a very good security practice.

<img width="1116" height="1200" alt="image" src="https://github.com/user-attachments/assets/6a2787c3-d42c-4c7c-b4d1-174699b4330d" />

**The better your password is, the less likely you are to fall victim to brute-force attacks.**

### **IMPORTANT: MAKE SURE TO SAVE YOUR PASSWORD BY WRITING IT DOWN OR USING ONE NOTE LIKE I AM!!**

* Once your password is created, start the configuration process.
* You can configure **802.1Q**, the IEEE standard for VLAN tagging.
* Remember, VLANs separate networks logically by segmenting them into different **broadcast domains**.
* You can also configure **802.1p**, which is associated with Layer 2 traffic prioritization and QoS.
* QoS, also known as **Quality of Service**, is used to assign priorities to network traffic.
* For security and traffic-management purposes, you can use **IGMP snooping**.
* IGMP snooping is a switch feature that monitors IGMP traffic and forwards multicast traffic only to interested ports, reducing unnecessary multicast traffic.

<img width="838" height="156" alt="image" src="https://github.com/user-attachments/assets/0f52888b-6e29-4686-b30c-7ed31c22ee0a" />

* **LAGs**, also known as **Link Aggregation Groups**, can help add fault tolerance and can combine multiple Ethernet links into a single logical link.

<img width="886" height="671" alt="image" src="https://github.com/user-attachments/assets/eae41d90-f359-4b61-93ca-b8ec46954b07" />

**VERY IMPORTANT: MAKE SURE TO TOGGLE LOOP PROTECTION ON. THIS HELPS PREVENT FLOODING AND LAYER 2 LOOPS, WHICH CAN CAUSE BROADCAST STORMS OR SHUT DOWN YOUR NETWORK.**

<img width="639" height="262" alt="image" src="https://github.com/user-attachments/assets/d9fca750-549a-4c81-9e62-834ad0d87f9a" />


