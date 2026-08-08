# Steps

* First, go to **Windows Server Manager**
* Navigate to **AD DS**
* If you do not see it, then you have not installed the tool yet. See the SOP labeled **"Windows Tools"**
* Then select **All Server Tasks**
* Then select **Configuration Wizard**
* If all steps were followed correctly, you should see this

<img width="1000" height="626" alt="image" src="https://github.com/user-attachments/assets/e3ae63df-6bbb-40c4-8233-e1fcf17f3e32" />

---

# Adding a forest

* Make sure to select **Add a forest**

<img width="464" height="113" alt="image" src="https://github.com/user-attachments/assets/5bbc0972-98ab-4e1a-8910-dff2434c313b" />

*This server will become your domain controller and host the new Active Directory forest.*

---

<img width="740" height="413" alt="image" src="https://github.com/user-attachments/assets/27d284e7-95ef-494e-861e-d36a88517820" />

* Proceed with setting a password for **DSRM**
* You can use a delegated DNS server; otherwise, you can skip that setting
* The paths are set by default. For a home lab, keep them as they are.

<img width="754" height="522" alt="image" src="https://github.com/user-attachments/assets/d627cc3e-655d-4868-9325-8b34a93ab90c" />

[[Microsoft Learn - AD DS Installation and Removal Wizard Page Descriptions](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/ad-ds-installation-and-removal-wizard-page-descriptions#BKMK_Paths)](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/ad-ds-installation-and-removal-wizard-page-descriptions#BKMK_Paths)

A good website to learn more about **AD Domain Controllers**.

---

<img width="779" height="536" alt="image" src="https://github.com/user-attachments/assets/7eca4d01-62a4-4884-9a08-6e26daa13de8" />

* You can import the scripts to automate further installations.

<img width="419" height="332" alt="image" src="https://github.com/user-attachments/assets/6e14b119-61a7-46a7-8553-96611b6962e8" />

* Once you are done, you should get to the **Prerequisites Check** tab.
* This is where you can check that everything is ready to install and complete the setup of your forest or child domain.
* Check for any errors and see if you can troubleshoot them. This will help improve your troubleshooting skills, which are important in I.T.
* I have a few errors to troubleshoot.

<img width="746" height="553" alt="image" src="https://github.com/user-attachments/assets/431d8bd9-bf69-49ac-b153-e4c838ebbe9e" />

