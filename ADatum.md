# Overview 
ADatum Corporation is a consulting company that has a main office in Montreal and branch offices in Seattle and New York. ADatum has a Microsoft 365 E5 subscription.

# Environment 
## Network Environment 
The network contains an on-premises Active Directory domain named adatum.com. The domain contains the servers shown in the following table.

| Name | OS | Role |
| ---- | --- | --- |
| DC1 | Windows Server 2019 | Domain Controller |
| Server 1 | Windows Server 2016 | Member server |
| Server 2 | Windows Server 2019 | Member server |

ADatum has a hybrid Azure AD tenant named adatum.com.
## Users and Groups 
The adatum.com tenant contains the users shown in the following table.
| Name | Azure AD role | Member of |
| ---- | --- | --- |
| User1 | Cloud Device Administrator | GroupA |
| User2 | Azure AD Joined Device Local Administrator | GroupB |
| User3 | Global Reader | GroupA, GroupB |
| User4 | Global Administrator | Group1 |

All users are assigned a Microsoft Office 365 license and an Enterprise Mobility + Security E3 license. Enterprise State Roaming is enabled for Group1 and GroupA.
Group1 and Group2 have a Membership type of Assigned.

## Devices 
ADatum has the Windows 10 devices shown in the following table.

| Name | Type | Member of | Scope(tags) |
| ---- | --- | --- | --- |
| Device1 | Corporate-owned | Group1 | Default |
| Device2 | Corporate-owned | Group1, Group2 | Tag2 |
| Device3 | Personally-owned | Group1 | Tag1 |
| Device4 | Personally-owned | Group2 | Tag2 |
| Device5 | Corporate-owned | Group3 | Default |

The Windows 10 devices are joined to Azure AD and enrolled in Microsoft Intune. The Windows 10 devices are configured as shown in the following table.
| Name | BitLocker Drive Encryption | Scure Boot| VPN connection |
| ---- | --- | --- | --- |
| Device1 | Yes | No | VPN1 |
| Device2 | Yes | Yes | VPN1, VPN3 |
| Device3 | No | No | VPN3 |
| Device4 | No | Yes | None |
| Device5 | Yes | No | None |

All the Azure AD joined devices have an executable file named C:\AppA.exe and a folder named D:\Folder1.
## Microsoft Intune Configuration
Microsoft Intune has the compliance policies shown in the following table.
| Name | Confiugraiton | Assignment |
| ---- | --- | --- |
| Policy1 | Require Bitlocker only | Group1 |
| Policy2 | Require Secure Boot only | Group1 |
| Policy3 | Require Bitlocker and Secure only | Group2 |

The compliance policy settings are shwon in the following exhibit.

- Mark devices with no compliance policy assigned as: Compliant
- Ehanced jailbreak detection: Disabled
- Compliance status validity peroid(days): 30

The Automatic Enrollment settings have the following configurations:
- MDM user scope: GroupA 
- MAM user scope: GroupB

You have an Endpoint protection configuration profile that has the following Controlled folder access settings:
- Name: Protection1 
- Folder protection: Enable

- List of apps that have access to protected folders: C:\*\AppA.exe 
- List of additional folders that need to be protected: D:\Folder1
- Assignments:
    - Included groups: Group2, GroupB

## Windows Autopilot Configuration
ADatum has a Windows Autopilot deployment profile configured as shown in the following exhibit.    

- Deployment mode: User-Driven
- Join to Microsoft Entra ID as: Microsoft Entra joined
- Skip AD connectivity check: No
- User account type: Standard
- Assiments:
    - Included groups: Group1
    - Excluded gorups: Group2

Currently, there are no devices deployed by using Windows Autopilot. The Intune connector for Active Directory is installed on Server1.

# Requirements
## Planned Changes
ADatum plans to implement the following changes:
- Purchase a new Windows 10 device named Device6 and enroll the device in Intune
- New computers will be deployed by using Windows Autopilot and will be hybrid Microsoft Entra joined. Deployed a network boundary configuration profile that will have the following settings:
    - Name: Boundary1
    - Network boundary: 192.168.1.0/24 
    - Scope tags: Tag1
    - Assignments:
        * Included groups: Group1, Group2

Deploy two VPN configuration profiles named Connection1 and Connection2 that will have the following settings:
- Name: Connection1
- Connection name: VPN1 
- Connection type: L2TP
- Assignments:
    * Included groups: Group1, Group2, GroupA
    * Excluded groups: --
- Name: Connection2
- Connection name: VPN2 
- Connection type: IKEv2 
- Assignments:
    * Included groups: GroupA 
    * Excluded groups: GroupB

## Technical Requirements
ADatum must meet the following technical requirements: 

Users in GroupA must be able to deploy new computers. Administrative effort must be minimized.