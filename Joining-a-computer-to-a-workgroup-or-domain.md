# Workgroup vs Domain Differences

## Workgroup

A **workgroup** is a peer-to-peer network where each computer manages its own users and security settings.

- Commonly used for **home networks, home labs, and small businesses**.
- Best suited for smaller environments.
- Each machine has its own local user accounts.
- There is no centralized management.

A workgroup does not have a strict limit of 10 machines, but it is generally used for smaller networks where centralized administration is not required.

---

## Domain

A **domain** is a centralized network environment managed by a **Domain Controller (DC)** using **Active Directory Domain Services (AD DS)**.

- Used in **medium-sized businesses and enterprise environments**.
- Can support **hundreds or thousands of computers and users**.
- Provides centralized user management, security policies, and permissions.
- Allows administrators to manage multiple computers from one location.

---

<img width="1331" height="750" alt="image" src="https://github.com/user-attachments/assets/781369e2-f1d1-4712-a554-b84e13f7f03f" />

---

## My Home Lab Choice

For my particular home lab, I am going to use a **domain environment** to learn how a **Domain Controller** works and gain hands-on experience with **Active Directory**.

Although a workgroup would be sufficient for a small home network, using a domain will allow me to practice enterprise networking concepts such as:

- Creating users and groups
- Managing computers through Active Directory
- Applying Group Policies
- Understanding domain authentication

---

# Setting Up a Domain or Workgroup

To join a Windows computer to a workgroup or domain:

1. Open **Search**.
2. Search for **"Advanced system settings"**.
3. Open **System Properties**.
4. Go to the **Computer Name** tab.
5. Select **Change**.
6. Choose either:
   - **Workgroup** to join a workgroup.
   - **Domain** to join an Active Directory domain.
7. Enter the name of the workgroup or domain.
8. Restart the computer to apply changes.

---

## Network ID Setup

1. Open **System Properties**.
2. Select **Network ID**.
3. Choose the appropriate network option:
   - **"This computer is part of a business network"** for a domain environment.
   - **"This computer is for home or small office use"** for a workgroup environment.
4. Follow the setup wizard.

---

<img width="1336" height="744" alt="image" src="https://github.com/user-attachments/assets/e961d0fb-8dcb-47e9-9cec-3ee0df600554" />

<img width="522" height="337" alt="image" src="https://github.com/user-attachments/assets/f1f65f13-10f7-47f8-acae-c53fff3b4cdf" />

---

## Home Lab Domain Setup Goal

The goal of this lab is to build a small Active Directory environment by:

- Installing Windows Server
- Configuring Active Directory Domain Services
- Promoting the server to a Domain Controller
- Creating users and groups
- Joining client machines to the domain
- Testing centralized management features


