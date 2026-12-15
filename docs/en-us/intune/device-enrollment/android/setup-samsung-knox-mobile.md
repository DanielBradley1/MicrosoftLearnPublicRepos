<!-- Source: https://learn.microsoft.com/en-us/intune/device-enrollment/android/setup-samsung-knox-mobile -->
<!-- Sitemap-Last-Modified: 2026-11-12 -->

# Enroll devices in Microsoft Intune with Samsung Knox Mobile Enrollment

Important

Android device administrator \(DA\) management is deprecated. It's no longer available for devices with access to Google Mobile Services \(GMS\). If you currently use DA management, we recommend switching to another Android management option.

Support and help documentation remain available for some Android 15 and earlier devices without GMS. For more information, see [Ending support for Android device administrator on GMS devices](https://techcommunity.microsoft.com/t5/intune-customer-success/microsoft-intune-ending-support-for-android-device-administrator/ba-p/3915443).

Use Samsung Knox Mobile Enrollment to bulk enroll enterprise devices in Intune. Knox Mobile Enrollment enables device enrollment to happen straight out-of-the-box after you turn on the device. Enrollment is supported for the following Android Enterprise device types:

- Dedicated devices
- Fully managed devices
- Corporate-owned devices with a work profile

You must have a Samsung Knox account to access Knox Mobile Enrollment services in the Knox Admin Portal. Samsung Knox accounts require approval from Samsung, which can take one to two business days.

## Create profile

To use Microsoft Intune and Knox Mobile Enrollment together, create a profile in the Knox Admin Portal. Add Microsoft Intune to the profile as your enterprise mobility management \(EMM\) solution.

**Custom JSON data** appears optional in the Knox Admin Portal, but Microsoft Intune requires it for a successful enrollment. Enter the following JSON data:

```json
{"com.google.android.apps.work.clouddpc.EXTRA_ENROLLMENT_TOKEN": "enter Intune enrollment token string"}
```

Add your enrollment token to the string where indicated. Also, configure these device settings in the profile:

- **QR code for enrollment** \(optional\): Add a QR code to speed up device enrollment.
- **System applications**: Leave all system apps enabled to ensure all apps are available in the profile. If you don't select this value, some default system apps are excluded from the apps tray.
- **Company name**: Enter your organization's name. The name appears onscreen during device enrollment.

## Upload devices

Assign your profile to Android devices you upload in the Knox Admin Portal. Supported upload methods include:

- Samsung-approved resellers: A Samsung-approved reseller can automatically upload your organization's purchased devices in the Knox Admin Portal, where you can manage them. Use this option if you purchase devices through a Samsung-approved reseller.
- Knox Deployment App: You don't need to work with a reseller to upload devices in the Knox Deployment App. Use the app to enroll existing devices that you previously set up in Knox Mobile Enrollment. Use Bluetooth or NFC to add devices to the Knox Admin Portal.

## Related content

- [Get started with Knox Mobile Enrollment](https://docs.samsungknox.com/admin/knox-mobile-enrollment/get-started/get-started-with-knox-mobile-enrollment/)
- [About Knox Deployment App](https://docs.samsungknox.com/admin/knox-mobile-enrollment/about-kda.htm)
