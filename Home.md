# [Mange devices remotely](https://learn.microsoft.com/en-us/training/modules/enroll-devices-use-intune/11-manage-devices-remotely)
- **Retire.** Removes managed app data (where applicable), settings, and email profiles that were assigned by using Intune. The device is removed from Intune management
- **Wipe.** Restores a device to its factory default settings. The user data is kept if you choose the Retain enrollment state and user account checkbox. Otherwise, all data, apps, and settings will be removed.
- **Delete.** Remove devices from the Intune portal. The next time the device checks in, any company data on it will be removed.
- **Remote lock (Android, iOS, macOS).** Locks the device. To unlock the device, the device owner enters their passcode. Devices that don't have a PIN or password can't be remotely locked.
- **Sync.** Forces the selected device to immediately check-in with Intune and immediately receives any pending actions or policies that have been assigned to it. This feature can help you immediately validate and troubleshoot policies you've assigned, without waiting for the next scheduled check-in.
- **Reset passcode (iOs/Android).** A device level reset of the passcode for the entire device.
- **Restart.** Causes the device you choose to be restarted (within 5 minutes). The device owner isn't automatically notified of the restart, and they might lose work. Not supported for macOS or Android work profile devices.
- **Fresh Start (Windows 10 and later only).** Removes any apps that are installed on a PC. Fresh Start helps remove preinstalled (OEM) apps that are typically installed with a new PC.
- **AutoPilot Reset (Windows 10 and later only).** Initiates the reset process, avoiding the need for IT staff or other administrators to visit each machine to initiate the process.
- **Quick scan (Windows 10 and later only).** Performs a Microsoft Defender quick scan. Looks at common locations where there could be malware registered, such as registry keys and known Windows startup folders.
- **Full scan (Windows 10 and later only).** Performs a Microsoft Defender full scan.
- **Update Microsoft Defender Security Intelligence.** Instructs the device to check for signature updates.
- **BitLocker key rotation.** Remotely rotate the BitLocker recovery key of a device that runs version 1909 or later.
- **Rename Device.** The Rename device action lets you rename a device that is enrolled in Intune. The device's name is changed in Intune and on the device.
- **New Remote Assistance Session.** Devices managed by Intune can be administered remotely using TeamViewer. TeamViewer is a third-party program that you purchase separately.
- **Locate device (Windows 10 and later, iOS, Android Enterprise dedicated).** Identifies the location (or last known location of Android dedicated devices) of a device or initiates a sound alert to assist in finding devices that support this feature.

# [Types of device profiles](https://learn.microsoft.com/en-us/training/modules/execute-device-profiles/2-explore-intune-device-profiles)

- **Administrative Templates:** The administrative templates include hundreds of settings that control features in Microsoft Edge version 77 and later, Internet Explorer, Microsoft Office programs, remote desktop, OneDrive, passwords and PINs, and more. These settings allow group administrators to manage ADMX-backed group policies using the cloud.
- **Certificates:** Certificates configure trusted, Simple Certificate Enrollment Protocol (SCEP), and Public Key Cryptography Standards (PKCS) certificates that can be assigned to devices, and used to authenticate Wi-Fi, VPN, and email profiles.
- **Device features - iOS and macOS:** Device features control features on iOS and macOS devices, such as AirPrint, notifications, and shared device configurations.
- **Device restrictions:** Device restrictions control security, hardware, data sharing, and more settings on the devices. For example, create a device restriction profile that prevents iOS device users from using the device camera.
- **Edition upgrade and mode switch:** Windows edition upgrades automatically upgrade devices that run some versions of Windows to a newer edition.
- **Email.** The email settings profile creates, assigns, and monitors Exchange ActiveSync email settings on the devices. Email profiles help ensure consistency, reduce support calls, and let end-users access company email on their personal devices, without any required setup on their part.
- **Endpoint protection:** Endpoint protection settings for Windows configure BitLocker and Microsoft Defender settings for Windows devices.
- **Identity protection:** Identity protection controls the Windows Hello for Business experience on Windows 10 and Windows 10 Mobile devices. Configure these settings to make Windows Hello for Business available to users and devices, and to specify requirements for device PINs and gestures.
- **Kiosk:** The kiosk settings profile configures a device to run one app or run multiple apps. You can also customize other features on your kiosk, including a start menu and a web browser.
- **VPN:** VPN settings assign VPN profiles to users and devices in your organization, so they can easily and securely connect to the network. Virtual private networks (VPNs) give users secure remote access to your company network. Devices use a VPN connection profile to start a connection with your VPN server.
- **Wi-Fi:** Wi-Fi settings assign wireless network settings to users and devices. When you assign a Wi-Fi profile, users get access to your corporate Wi-Fi without having to configure it themselves.
- **Custom profile:** Use Open Mobile Alliance Uniform Resource Identifier (**OMA-URI**) to assign device settings that aren't built-into Intune. .

# [Role-based access control (RBAC) with Microsoft Intune](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/role-based-access-control)

- **Application Manager:** Manages mobile and managed applications, can read device information and can view device configuration profiles.
- **Endpoint Privilege Manager:** Manages Endpoint Privilege Management policies in the Intune console.
- **Endpoint Privilege Reader:** Endpoint Privilege Readers can view Endpoint Privilege Management policies in the Intune console.
- **Endpoint Security Manager:** Manages security and compliance features, such as security baselines, device compliance, Conditional Access, and Microsoft Defender for Endpoint.
- **AHelp Desk Operator:** Performs remote tasks on users and devices, and can assign applications or policies to users or devices.
- **Intune Role Administrator:** Manages custom Intune roles and adds assignments for built-in Intune roles. It's the only Intune role that can assign permissions to Administrators.
- **Policy and Profile Manager:** Manages compliance policy, configuration profiles, Apple enrollment, corporate device identifiers, and security baselines.
- **Read Only Operator:** Views user, device, enrollment, configuration, and application information. Can't make changes to Intune.
- **School Administrator:** School Administrators manage apps, settings, and devices for their groups in Intune for Education. They can take remote actions on devices, including remotely locking them, restarting them, and retiring them from management.