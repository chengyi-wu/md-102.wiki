# Overview

Contoso, Ltd. is a consulting company that has a main office in Montreal and two branch offices in Seattle and New York. Contoso has the users and computers shown in the following table.

| Locaiton | Users | Laptops | Desktop computers| Mobile devices|
| ---- | ---- | ---- | ---- | ---- |
| Montreal | 2,500 | 2,800 | 300 | 3,100 |
| Seattle | 1,000 | 1,100 | 200 | 1,500 |
| New York | 300 | 320 | 30 | 400 |

The company has IT, human resources (HR), legal (LEG), marketing (MKG), and finance (FIN) departments.

Contoso recently purchased a Microsoft 365 subscription.

The company is opening a new branch office in Phoenix. Most of the users in the Phoenix office will work from home.

# Existing Environment
The network contains an Active Directory domain named contoso.com that is synced to Azure AD.

All member servers run Windows Server 2016. All laptops and desktop computers run Windows 10 Enterprise.

The computers are managed by using Microsoft Configuration Manager. The mobile devices are managed by using Microsoft Intune.

The naming convention for the computers is the department acronym, followed by a hyphen, and then four numbers, for example FIN-6785. All the computers are joined to the on-premises Active Directory domain.

Each department has an organizational unit (OU) that contains a child OU named Computers. Each computer account is in the Computers OU of its respective department.

## Intune Configuration
The domain has the users shown in the following table.

| Name | Role | Member of |
| ---- | ---- | ---- | 
| User1 | Intune administrator | GroupA |
| User2 | *None* | GroupB |

User2 is a device enrollment manager (DEM) in Intune.

The devices enrolled in Intune are shown in the following table.

| Name | Platform | Encryption | Member of |
| ---- | ---- | ---- | ---- |
| Device1 | Android | Disabled | Group1 |
| Device2 | iOS | *N/A* | Group2, Group3 |
| Device3 | Android | Disabled | Group2, Group3 |
| Device4 | iOS | *N/A* | Group2 |

The device compliance policies in Intune are configured as shown in the following table.

| Name | Platform | Requre Encryption | Assigned |
| ---- | ---- | ---- | ---- |
| Policy1 | Android | Not configured | Yes |
| Policy2 | iOS | *N/A* | Yes |
| Policy3 | Android | Required | Yes |

The device compliance policies have the assignments shown in the following table.

| Name | Include | Exclude |
| ---- | ---- | ---- | 
| Policy1 | Group3 | *None* |
| Policy2 | Group2 | Group3 |
| Policy3 | Group1 | *None* |

The device limit restrictions in Intune are configured as shown in the following table.

| Priority | Name | Device limit | Assigned to |
| ---- | ---- | ---- | ---- |
| 1 | Restriction1 | 15 | GroupB |
| 2 | Restriction2 | 10 | GroupA |
| Default | All Users | 5 | All Users |

# Requirements

## Planned changes 

Contoso plans to implement the following changes:
- Provide new computers to the Phoenix office users. The new computers have Windows 10 Pro preinstalled and were purchased already.
- Implement co-management for the computers.

## Technical Requirements
Contoso must meet the following technical requirements:
- Ensure that the users in a group named Group4 can only access Microsoft Exchange Online from devices that are enrolled in Intune.
- Deploy Windows 10 Enterprise to the computers of the Phoenix office users by using Windows Autopilot. 
- Create a provisioning package for new computers in the HR department.
- Block iOS devices from sending diagnostic and usage telemetry data.
- Use the principle of least privilege whenever possible.
- Enable the users in the MKG department to use App1.
- Pilot co-management for the IT department.