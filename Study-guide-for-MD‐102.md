## Chapter 1 - Deploy Windows client

* **Skill 1.1 : Prepare for a Windows client deployment**
* **Skill 1.2 : Plan and implement a Windows client deployment by using Windows**
* **Skill 1.3 : Plan and implement a Windows client deployment by using MDT**
* **Skill 1.4 : Configure remote management**

### Skill 1.1

1. Select a deployment tool based on requirements
1. Choose between migrate and rebuild
1. Choose an imaging and/or provisioning strategy
1. Select a Windows edition based on requirements
1. Implement subscription-based activation

### Notes

Windows 11 is released using a continous delivery model known as **_Windows as a Service_**, with a new version of Windows 11 available annually.

Methods for deploying and configuring Windows

|Method|Description|
|------|-----------|
|Windows Autopilot| Transforms an existing Windows 11 installation, join the device to Azure AD, and enroll it into a Mobile Device Management solution to complete the configuration. Deploy Windows 11 on an existing Windows 7,8.1, or 10 device|
|Windows 11 subscription activation| Upgrade the Windows edition seamlessly without requiring intervention or rebooting of the device|
|Azure AD / MDM | Cloud-based identity and management solution offering device,app, and security configuration|
|Provisioning packages|Small distributable .appx files that securely transform devices to meet organizational requirements|
|In-place upgrade| Upgrade an earlier version of Windows to Windows 10 while retaining all apps,user data, and settings|
|Bare metal| Deploy Windows 11 to newly built devices or wipe existing devices and deploy fresh Windows 11 images to them|
|Refresh(wipe and load)| Re-use existing devices. Retain user state(user data, Windows, and app settings). Wipe devices, deploy Windows 11 images to them and finally, restore the user state.|
|Replace|Purchase new devices. Back up the user state from the current device. Transform or wipe a pre-installed Windows 11 installation and restore the user state|

### Dynamic provisioning

**Traditional approach**

* Purchase or reprovision a device
* Wipe the device
* Replace the preinstalled operating system with a customized image
* Join an on-premises Active Directory
* Apply Group Policy settings
* Manage apps using Configuration Manager or MDT

**Cloud-based approach**

* Purchase or re-provision a device
* Apply a transformation to the preinstalled operating system
* Join Azure AD and enroll in MDM
* Use MDM to configure the device, enforce compliance with corporate policies, and add,
* remove, and configure apps

***Dynamic provisioning seeks to avoid needing on-premises infrastructure and resource-intensive reimaging procedures.***

[Windows 11 annual update is supported for maximum 24 monthns. (36 for Enterprise and Education editions)](https://learn.microsoft.com/es-es/windows/release-health/windows11-release-information)

**Types of transformations available currently when deploying dynacmic provisioning**

**Provisioning packages.** A provisioning package is created using the Windows Configuration
Designer and can send one or more configurations to apps and settings on adevice.

**Subscription Activation.** Windows 11 Subscription Activation allows you to automatically
upgrade devices from Windows 11 Pro to Windows 11 Enterprise without entering a
product key or performing a restart.

**Azure AD join with automatic MDM enrollment.** A device can be joined to Azure
AD and automatically enrolled into the organizational MDM solution by having users
enter their work or school account details. Once enrolled, MDM will configure the
device to the organization’s policies.

