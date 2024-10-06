## Choose device join type

Microsoft Entra Registered Devices
Microsoft Entra Registered Devices are devices that have been associated with an Microsoft Entra ID tenant but remain primarily managed by a personal account. These devices are typically non-domain-joined and are often personal devices used to access corporate resources.

Key characteristics of Microsoft Entra Registered Devices:
Ideal for bring-your-own-device (BYOD) scenarios.
Allows access to Microsoft Entra ID resources.
Limited management control compared to domain-joined devices.


Microsoft Entra Joined Devices
Microsoft Entra Joined Devices are domain-joined devices that have established a trust relationship with Microsoft Entra ID. These devices are fully registered in Microsoft Entra ID and are managed centrally through Microsoft Entra ID policies and settings.

Key characteristics of Microsoft Entra Joined Devices:
Full integration with Microsoft Entra ID for policy enforcement and access control.
Supports single sign-on (SSO) and conditional access policies.
Enables seamless access to Azure and Microsoft 365 resources.


Microsoft Entra Hybrid Joined Devices
Microsoft Entra Hybrid Joined Devices represent devices that are domain-joined to an on-premises Active Directory and have established a connection with Microsoft Entra ID. This hybrid approach allows organizations to retain their existing on-premises infrastructure while leveraging Microsoft Entra ID features.

Key characteristics of Microsoft Entra Hybrid Joined Devices:
Combines the capabilities of on-premises AD and Microsoft Entra ID.
Enables seamless access to both on-premises and cloud resources.
Requires Microsoft Entra Connect to synchronize on-premises AD with Microsoft Entra ID.