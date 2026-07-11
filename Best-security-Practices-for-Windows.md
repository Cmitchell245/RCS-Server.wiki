
This SOP outlines the steps used to secure a Windows desktop by applying basic security hardening practices. The goal is to reduce unnecessary access, improve account security, protect data, and follow industry best practices for endpoint security.

## Scope

This procedure applies to Windows desktop systems that require improved security for personal, lab, or small business environments.

## Requirements

Before beginning:

• Windows Pro edition recommended  
• Administrator access required  
• External USB drive available for BitLocker recovery key backup  
• Password manager configured for secure credential storage  
• Internet connection available for Windows updates  

# Procedure

## 1. Update Windows

1. Open Windows Settings

2. Navigate to:

```
Windows Update
```

3. Check for available updates

4. Install all security and feature updates

5. Restart the computer if required

Keeping Windows updated helps protect against known vulnerabilities.

---

## 2. Disable Unnecessary Accounts

1. Open Computer Management

2. Navigate to:

```
Local Users and Groups → Users
```

3. Disable the Guest account

The Guest account should remain disabled unless specifically required.

4. Disable the built-in Administrator account

A separate administrator account will be created for administrative tasks.

---

## 3. Create a Separate Administrator Account

1. Open Computer Management

2. Navigate to:

```
Local Users and Groups → Users
```

3. Create a new user account

4. Add the account to the Administrators group

5. Use this account only for administrative tasks

The purpose is to separate normal daily activity from privileged actions.

---

## 4. Convert Daily Account to Standard User

1. Open Computer Management

2. Locate the main user account

3. Change the account type to Standard User

Using a standard account follows the principle of least privilege and reduces the impact of malware or unauthorized changes.

---

## 5. Enable BitLocker Drive Encryption

1. Open Control Panel

2. Navigate to:

```
System and Security → BitLocker Drive Encryption
```

3. Enable BitLocker on the system drive

4. Save the recovery key securely

5. Store a backup copy on a USB drive

BitLocker protects data if the device is lost, stolen, or the drive is removed.

---

## 6. Configure Password Security

1. Create strong unique passwords

2. Store credentials securely using a password manager

3. Avoid storing passwords in plain text files

4. Keep recovery information in a secure location

---

## 7. Configure Windows Firewall

1. Open Windows Security

2. Navigate to:

```
Firewall & network protection
```

3. Verify firewall protection is enabled for:

• Domain networks  
• Private networks  
• Public networks  

4. Review allowed applications and remove unnecessary access.

---

## 8. Verify Security Settings

Confirm the following:

☑ Guest account disabled  
☑ Built-in Administrator account disabled  
☑ Separate administrator account created  
☑ Daily account uses standard privileges  
☑ BitLocker enabled  
☑ Recovery key backed up  
☑ Password manager configured  
☑ Windows updated  
☑ Firewall enabled  

---

# Result

After completing this procedure, the Windows system will have improved security through account separation, encryption, patch management, firewall protection, and least privilege practices.

These steps provide a foundation for endpoint security and follow common practices used by IT professionals when preparing and securing workstations.