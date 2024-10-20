## Microsoft Entra registered

The goal of **Microsoft Entra registered** - also known as Workplace joined - devices is to provide your users with support for bring your own device (BYOD) or mobile device scenarios. In these scenarios, a user can access your organization's resources using a personal device.

|Microsoft Entra registered | Description|
|-- | --|
Definition | Registered to Microsoft Entra ID without requiring organizational account to sign in to the device
Primary audience | Applicable to all users with the following criteria:Bring your own deviceMobile devices
Device ownership | User or Organization
Operating Systems | Windows 10 or newer macOS 10.15 iOS 15 Android Linux: Ubuntu 20.04/22.04 LTS Red Hat Enterprise Linux 8/9 LTS
Provisioning | Windows 10 or newer – SettingsiOS/Android – Company Portal or Microsoft Authenticator appmacOS – Company PortalLinux - Intune Agent
Device sign in options | End-user local credentials Password Windows Hello PIN Biometrics or pattern for other devices
Device management | Mobile Device Management (example: Microsoft Intune)Mobile Application Management
Key capabilities | Single sign-on (SSO) to cloud resourcesConditional Access when enrolled into IntuneConditional Access via App protection policyEnables Phone sign in with Microsoft Authenticator app

Microsoft Entra registration can be accomplished when accessing a work application for the first time or manually using the Windows 10 or Windows 11 Settings menu.

### Scenarios
A user in your organization wants to access your benefits enrollment tool from their home PC. Your organization requires that anyone accesses this tool from an Intune compliant device. The user registers their home PC with Microsoft Entra ID and Enrolls the device in Intune, then the required Intune policies are enforced giving the user access to their resources.

Another user wants to access their organizational email on their personal Android phone that is rooted. Your company requires a compliant device and has an Intune device compliance policy to block any rooted devices. The employee is stopped from accessing organizational resources on this device.

## Microsoft Entra joined
Any organization can deploy Microsoft Entra joined devices no matter the size or industry. Microsoft Entra join works even in hybrid environments, enabling access to both cloud and on-premises apps and resources.

<html>
<body>

Microsoft Entra join | Description
-- | --
Definition | Joined only to Microsoft Entra ID requiring organizational account to sign in to the device
Primary audience | Suitable for both cloud-only and hybrid organizations.
  | Applicable to all users in an organization
Device ownership | Organization
Operating Systems | All Windows 11 and Windows 10 devices except Home editions
  | [	Windows Server 2019 and newer Virtual Machines running in Azure](https://learn.microsoft.com/en-us/entra/identity/devices/howto-vm-sign-in-azure-ad-windows)
Provisioning | Self-service: Windows Out of Box Experience (OOBE) or Settings
  | Bulk enrollment
  | Windows Autopilot
Device sign in options | Organizational accounts using:
  | Password
  | [Passwordless](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-passwordless) options like [Windows Hello for Business](https://learn.microsoft.com/en-us/windows/security/identity-protection/hello-for-business/hello-planning-guide) and FIDO2.0 security keys.
Device management | Mobile Device Management (example: Microsoft Intune)
  | [Configuration Manager standalone or co-management with Microsoft Intune](https://learn.microsoft.com/en-us/mem/configmgr/comanage/overview)
Key capabilities | single sign-on (SSO) to both cloud and on-premises resources
  | Conditional Access through mobile device management (MDM) enrollment and compliance evaluation
  | [Self-service Password Reset and Windows Hello PIN reset on lock screen](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-sspr-windows)

You sign in to Microsoft Entra joined devices using a Microsoft Entra account. Access to resources can be controlled based on your account and [Conditional Access policies](https://learn.microsoft.com/en-us/entra/identity/conditional-access/howto-conditional-access-policy-compliant-device) applied to the device.

Microsoft Entra join can be accomplished using:
1.  self-service options like the Out of Box Experience (OOBE)
1. bulk enrollment
1. [Windows Autopilot](https://learn.microsoft.com/en-us/autopilot/enrollment-autopilot).

Microsoft Entra joined devices can still maintain single sign-on access to on-premises resources when they are on the organization's network. Devices that are Microsoft Entra joined can still authenticate to on-premises servers like file, print, and other applications.

## Scenarios
Microsoft Entra join can be used in various scenarios like:

* You want to transition to cloud-based infrastructure using Microsoft Entra ID and MDM like Intune.
* You can't use an on-premises domain join, for example, if you need to get mobile devices such as tablets and phones under control.
* Your users primarily need to access Microsoft 365 or other software as a service (SaaS) apps integrated with Microsoft Entra ID.
* You want to manage a group of users in Microsoft Entra ID instead of in Active Directory. This scenario can apply, for example, to seasonal workers, contractors, or students.
* You want to provide joining capabilities to workers who work from home or are in remote branch offices with limited on-premises infrastructure.

## Microsoft Entra hybrid

Organizations with existing Active Directory implementations can benefit from some of the functionality provided by Microsoft Entra ID by implementing Microsoft Entra hybrid joined devices. These devices are joined to your on-premises Active Directory and registered with Microsoft Entra ID.

Microsoft Entra hybrid joined devices require network line of sight to your on-premises domain controllers periodically. Without this connection, devices become unusable. If this requirement is a concern, consider [Microsoft Entra joining](https://learn.microsoft.com/en-us/entra/identity/devices/concept-directory-join) your devices.


Microsoft Entra hybrid join | Description
-- | --
Definition | Joined to on-premises Microsoft Windows Server Active Directory and Microsoft Entra ID requiring organizational account to sign in to the device
Primary audience | Suitable for hybrid organizations with existing on-premises Microsoft Windows Server Active Directory infrastructure
  | Applicable to all users in an organization
Device ownership | Organization
Operating Systems | Windows 11 or Windows 10 except Home editions
  | Windows Server 2016, 2019, and 2022
Provisioning | Windows 11, Windows 10, Windows Server 2016/2019/2022
  | Domain join by IT and autojoin via Microsoft Entra Connect or AD FS config
  | Domain join by Windows Autopilot and autojoin via Microsoft Entra Connect or AD FS config
Device sign in options | Organizational accounts using:
  | Password
  | Passwordless options like Windows Hello for Business and FIDO2.0 security keys.
Device management | Group Policy
  | Configuration Manager standalone or co-management with Microsoft Intune
Key capabilities | single sign-on (SSO) to both cloud and on-premises resources
  | Conditional Access through Domain join or through Intune if co-managed
  | Self-service Password Reset and Windows Hello PIN reset on lock screen

<!--EndFragment-->
</body>
</html>Microsoft Entra hybrid join	Description
Definition	Joined to on-premises Microsoft Windows Server Active Directory and Microsoft Entra ID requiring organizational account to sign in to the device
Primary audience	Suitable for hybrid organizations with existing on-premises Microsoft Windows Server Active Directory infrastructure
Applicable to all users in an organization
Device ownership	Organization
Operating Systems	Windows 11 or Windows 10 except Home editions
Windows Server 2016, 2019, and 2022
Provisioning	Windows 11, Windows 10, Windows Server 2016/2019/2022
Domain join by IT and autojoin via Microsoft Entra Connect or AD FS config
Domain join by Windows Autopilot and autojoin via Microsoft Entra Connect or AD FS config
Device sign in options	Organizational accounts using:
Password
[Passwordless](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-passwordless) options like [Windows Hello for Business](https://learn.microsoft.com/en-us/windows/security/identity-protection/hello-for-business/hello-planning-guide) and FIDO2.0 security keys.
Device management	[Group Policy](https://learn.microsoft.com/en-us/mem/configmgr/comanage/faq#my-environment-has-too-many-group-policy-objects-and-legacy-authenticated-apps--do-i-have-to-use-hybrid-azure-ad-)
[Configuration Manager standalone or co-management with Microsoft Intune](https://learn.microsoft.com/en-us/mem/configmgr/comanage/overview)
Key capabilities	single sign-on (SSO) to both cloud and on-premises resources
Conditional Access through Domain join or through Intune if co-managed
[Self-service Password Reset and Windows Hello PIN reset on lock screen](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-sspr-windows)