<!-- Source: https://learn.microsoft.com/en-us/defender-for-identity/uninstall-sensor -->
<!-- Sitemap-Last-Modified: 2026-10-20 -->

# Remove the Microsoft Defender for Identity sensor

Remove the Microsoft Defender for Identity sensor when you need to decommission a server, clean up orphaned or duplicate sensor entries, or stop Defender for Identity monitoring on a specific server. For sensors onboarded without Microsoft Defender for Endpoint deployment, follow the dedicated offboarding procedure before removing the sensor entry.

## Offboard a server without Defender for Endpoint deployment

For a server onboarded without Defender for Endpoint deployment, run the deployment tool with an `.offboarding` file before removing the v3.x sensor from the portal. Removing the portal entry alone doesn't uninstall the v3.x sensor component. The v3.x sensor can continue sending data and reactivate.

1. On the **Sensor management** tab of the **On-premises** page in the Microsoft Defender portal at [https://security.microsoft.com/securitysettings/identities](https://security.microsoft.com/securitysettings/identities), select the sensor you would like to offboard, and then select **Delete**.
2. In the removal dialog, select **Download offboarding package**.

   [![Screenshot of the sensor removal dialog with Download offboarding package and Remove sensor options.](https://learn.microsoft.com/en-us/defender-for-identity/media/remove-sensor-without-defender-for-endpoint-deployment.png)](https://learn.microsoft.com/en-us/defender-for-identity/media/remove-sensor-without-defender-for-endpoint-deployment.png#lightbox)
3. Copy the downloaded ZIP file to the server, and extract its contents.
4. Open PowerShell as an administrator, and change to the extracted package folder.
5. Run the deployment tool with the full path to the `.offboarding` file:

   ```powershell
   .\DefenderDeploymentTool_Offboard.exe -Offboard -File:"C:\Path\WindowsDefenderATP_valid_until_YYYY-MM-DD.offboarding"
   ```


   To run without confirmation prompts or dialogs, add the optional `-YES` and `-Quiet` parameters.

6. After offboarding finishes, return to the **Sensor management** tab and remove the sensor.

## Delete a sensor

### For sensor v3.x

Important

For a v3.x sensor onboarded without Defender for Endpoint deployment, selecting **Delete** only opens the removal dialog. Complete the [server offboarding steps](#offboard-a-server-without-defender-for-endpoint-deployment) before selecting **Remove sensor** to delete its portal entry.

To delete a v3.x sensor from the Microsoft Defender portal, follow these steps:

1. On the **Sensor management** tab of the **On-premises** page in the Microsoft Defender portal at [https://security.microsoft.com/securitysettings/identities](https://security.microsoft.com/securitysettings/identities), select the server where you want to deactivate Defender for Identity capabilities.
2. Select **Delete**, and confirm your selection.

   [![Screenshot of the Sensor management tab with the Delete action for a selected sensor.](https://learn.microsoft.com/en-us/defender-for-identity/media/screenshot-that-shows-how-to-delete-a-sensor.png)](https://learn.microsoft.com/en-us/defender-for-identity/media/screenshot-that-shows-how-to-delete-a-sensor.png#lightbox)

## Delete and uninstall a sensor v2.x from a domain controller

Important

We recommend removing the sensor from the domain controller before demoting the domain controller.

To remove sensor v2.x from a domain controller and delete its portal entry, follow these steps:

1. Sign in to the domain controller with administrative privileges.
2. From the Windows **Start** menu, select **Settings** > **Control Panel** > **Add/ Remove Programs**.
3. Select the sensor installation, select **Uninstall**, and follow the instructions to remove the sensor.
4. After the uninstall finishes, open the [Microsoft Defender portal](https://security.microsoft.com).
5. On the **Sensor management** tab of the **On-premises** page at [https://security.microsoft.com/securitysettings/identities](https://security.microsoft.com/securitysettings/identities), select the domain controller, and then select **Delete**.

## Remove an orphaned sensor

A sensor can be orphaned when a domain controller was deleted without first uninstalling the sensor, and the sensor still appears in the Microsoft Defender portal.

1. On the **Sensor management** tab of the **On-premises** page in the Microsoft Defender portal at [https://security.microsoft.com/securitysettings/identities](https://security.microsoft.com/securitysettings/identities), locate the orphaned sensor and select **Delete** \(trash can icon\).

   ![Screenshot of the Defender for Identity sensors page showing the delete option for an orphaned sensor.](https://learn.microsoft.com/en-us/defender-for-identity/media/delete-orphaned-sensor.png)

## Remove a duplicate sensor

A duplicate sensor entry can appear after an in-place sensor upgrade, where the sensor is listed twice in the Microsoft Defender portal.

1. On the **Sensor management** tab of the **On-premises** page in the Microsoft Defender portal at [https://security.microsoft.com/securitysettings/identities](https://security.microsoft.com/securitysettings/identities), locate the duplicate sensor. It is the entry with the **Unknown** status.
2. At the end of the row, select **Delete** \(trash can icon\).

## Uninstall the Defender for Identity sensor silently

Use the following command to perform a silent uninstall of the Defender for Identity sensor:

### Syntax

The following command shows the available options for removing the sensor from the command line, including optional silent and help switches.

```cmd
"Azure ATP sensor Setup.exe" [/quiet] [/Uninstall] [/Help]
```

### Installation options

| Name | Syntax | Mandatory for silent uninstallation? | Description |
| --- | --- | --- | --- |
| Quiet | /quiet | Yes | Runs the uninstaller displaying no UI and no prompts. |
| Uninstall | /uninstall | Yes | Runs the silent uninstallation of the Defender for Identity sensor from the server. |
| Help | /help | No | Provides help and quick reference. Displays the correct use of the setup command including a list of all options and behaviors. |

### Examples

To silently uninstall the Defender for Identity sensor from the server:

```cmd
"Azure ATP sensor Setup.exe" /quiet /uninstall
```

## Related content

- [Manage and update Microsoft Defender for Identity sensors](https://learn.microsoft.com/en-us/defender-for-identity/sensor-settings)
