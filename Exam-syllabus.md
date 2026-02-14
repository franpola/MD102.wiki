$\color{#f00}{\textsf{lorem ipsum}}$

## Audience profile
As a candidate for this exam, you have subject matter expertise managing devices and client applications in a Microsoft 365 tenant by using Microsoft Intune. You’re responsible for:

  1. Implementing solutions for efficient deployment and management of endpoints on various operating systems, platforms, and device types.

  2. Implementing and managing endpoints at scale by using Microsoft Intune, Microsoft Intune Suite, Windows Autopilot, Microsoft Copilot for Security, Microsoft Defender for Endpoint, Microsoft Entra ID, Azure Virtual Desktop, and Windows 365.

  3. Implementing identity, security, access, policies, updates, and apps for endpoints.

As an endpoint administrator, you collaborate with architects, Microsoft 365 administrators, security administrators, and other workload administrators to plan and implement a modern workplace strategy that meets the business needs of an organization.

You must have experience with Microsoft Entra ID and Microsoft 365 technologies, including Intune, as well as strong skills and experience in deploying, configuring, and maintaining Windows client and non-Windows devices.

### Skills at a glance

**Prepare infrastructure for devices (25–30%)**

**Manage and maintain devices (30–35%)**

**Manage applications (15–20%)**

**Protect devices (15–20%)**

## 1. Prepare infrastructure for devices (25–30%)
### Add devices to Microsoft Entra ID
* Microsoft Entra ID
* [Choose an appropiate device join type](https://github.com/franpola/MD102/wiki/Add-devices-to-Microsoft-Entra-ID#choose-device-join-type)
* Join devices to Microsoft Entra ID
* Register devices to Microsoft Entra ID
* Plan and implement groups for devices in Microsoft Entra ID

Notes to Microsoft Entra ID
 - Flat, no container hierarchy
 - less fine-grained admin control
 - uses RBAC
 - Has profiles and group assignments
 - Relies on Security Assertion Markup Language(SAML), an open standard based on XML that allows SSO and identity federation and Oauth
 



### Enroll devices to Microsoft Intune
* Configure enrollment settings
   * [Link](https://learn.microsoft.com/en-us/mem/intune/fundamentals/deployment-guide-enrollment)
* Configure automatic enrollment for Windows and bulk enrollment for iOS and Android
   * [Link](https://learn.microsoft.com/en-us/mem/intune/enrollment/windows-enroll)
* Configure enrollment profiles for Android devices, including fully managed, dedicated, corporate owned, and work profile
   * [Link](https://learn.microsoft.com/en-us/mem/intune/fundamentals/deployment-guide-enrollment-android)
### Implement identity and compliance
* Manage roles in Intune
* Implement compliance policies for all supported device platforms by using Intune
  * Compliance policies establish the regulations and configurations that a device must adhere to in order to be deemed compliant with Conditional Access policies. Additionally, compliance policies can be used to track and rectify compliance problems with devices independently of Conditional Access, starting with the Configuration Manager assessment rule.
* Implement Conditional Access policies that require a compliance status
* Configure Windows Hello for Business
* Implement and manage Local Administrative Passwords Solution (LAPS) for Microsoft Entra ID
* Manage the membership of local groups on Windows devices by using Intune

## Manage and maintain devices (30–35%)

### Deploy and upgrade Windows clients by using cloud-based tools
* Choose between Windows Autopilot and provisioning packages
* Choose a Windows Autopilot deployment mode
* Apply a device name template
* Implement Windows client deployment by using Windows Autopilot
* Create an Enrollment Status Page (ESP)
* Plan and implement provisioning packages
* Plan and implement device upgrades for Windows 11
* Implement a Windows 365 cloud PC deployment

### Plan and implement device configuration profiles

* Create device configuration profiles for Windows devices, including importing ADMX files
* Create device configuration profiles for Android devices
* Create device configuration profiles for iOS devices
* Create device configuration profiles for Mac OS devices
* Create device configuration profiles for Enterprise multi-session devices
* Target a profile by using filters

### Implement Intune Suite add-on capabilities
* Configure Endpoint Privilege Management
* Manage applications by using the Enterprise App Catalog
* Implement Microsoft Intune Advanced Analytics
* Configure Microsoft Intune Remote Help
* Identify use cases for Cloud PKI
* Implement Microsoft Tunnel for MAM

### Perform remote actions on devices
* Sync, restart, retire, or wipe devices
* Perform bulk remote actions
* Update Windows Defender security intelligence
* Rotate BitLocker recovery keys
* Run a device query by using KQL

## Manage applications (15–20%)

### Deploy and update apps
* Prepare applications for deployment by using Intune
* Deploy apps by using Intune
* Deploy Microsoft 365 Apps by using Intune
* Configure policies for Office apps
* Deploy Microsoft 365 Apps as part of a Windows Autopilot deployment by using the Microsoft Office Deployment Tool (ODT) or Office Customization Tool (OCT)
* Manage Microsoft 365 Apps by using the Microsoft 365 Apps admin center
* Deploy apps from platform-specific app stores by using Intune

### Plan and implement app protection and app configuration policies
* Plan and implement app protection policies
* Implement Conditional Access policies for app protection policies
* Plan and implement app configuration policies for managed apps and managed devices

## Protect devices (15–20%)
### Configure endpoint security
* Create antivirus policies
* Create disk encryption policies
* Create firewall policies
* Configure Attack surface reduction policies
* Plan and implement security baselines
* Integrate Intune with Microsoft Defender for Endpoint
* Onboard devices into Microsoft Defender for Endpoint

### Manage device updates by using Intune
* Plan for device updates
* Create and manage update rings by using Intune
* Create and manage update policies by using Intune, including iOS and Mac OS
* Manage Android updates by using configuration profiles or firmware-over-the-air (FOTA) deployments
* Configure Windows client delivery optimization by using Intune
* Monitor updates

## Study resources
We recommend that you train and get hands-on experience before you take the exam.

| Study resources | Links to learning and documentation |
|-----------------|-------------------------------------|
| Get trained | [Choose from self-paced learning paths and modules or take an instructor-led course](https://learn.microsoft.com/en-us/credentials/certifications/exams/md-102#two-ways-to-prepare) |
| Find documentation | [Windows Documentation](https://learn.microsoft.com/en-us/windows/) <br> [Windows client documentation for IT Pros](https://learn.microsoft.com/en-us/windows/resources/) <br> [Configure Windows client](https://learn.microsoft.com/en-us/windows/configuration/) <br> [Windows client deployment resources and documentation](https://learn.microsoft.com/en-us/windows/deployment/) <br> [Manage Windows client](https://learn.microsoft.com/en-us/windows/client-management/) <br> [Windows security](https://learn.microsoft.com/en-us/windows/security/) <br> [Windows Autopilot documentation](https://learn.microsoft.com/en-us/mem/autopilot/) <br> [Microsoft Intune documentation](https://learn.microsoft.com/en-us/mem/intune/) <br> [Microsoft Endpoint Manager documentation](https://learn.microsoft.com/en-us/mem/) <br> [Windows application management](https://learn.microsoft.com/en-us/windows/application-management/) |


