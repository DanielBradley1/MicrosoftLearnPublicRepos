<!-- Source: https://learn.microsoft.com/en-us/microsoft-365/backup/backup-restore-data?view=o365-worldwide -->
<!-- Sitemap-Last-Modified: 2026-11-20 -->

# Restore data in Microsoft 365 Backup

Once you back up your data, you might need to restore the data if there was an accidental deletion, ransomware attack, or other event. The restore feature in Microsoft 365 Backup is created to help you restore backed up data. It offers the capability to restore data either at the original location \(replacing existing data at that location\) or at a new location. It also offers the capability to restore normally or faster \(express\).

As part of restoring data from backup, admin needs to choose a *restore point* manually or from a tool-recommended OneDrive or SharePoint *express restore point*. A restore point is a prior point in time from which you can restore a healthy version of your content or metadata. For Exchange Online, if the data from a prior point in time is identical to the present state of your data, then there will be no items restored, including Restore to a new folder.

Currently, you can restore OneDrive accounts, SharePoint sites, Exchange mailbox content, and Entra directory objects from specific prior points in time from the backups.

Important

Granular restore is now generally available for SharePoint sites and OneDrive accounts. Beyond full site/account restores, M365 Backup admins can browse and search restore points within the most recent 14 days to recover specific files and folders.

  


<iframe src="https://learn-video.azurefd.net/vod/player?id=c9a4ced2-7ce3-4bc9-b42f-876b05497e1b" allowfullscreen="true" data-linktype="external" frameborder="0"></iframe>

  


## Restore point frequency

The restore point frequency, also known as the [recovery point objective](https://learn.microsoft.com/en-us/microsoft-365/backup/backup-faq?view=o365-worldwide#what-is-the-service-recovery-point-objective) \(RPO\), defines the maximum amount of time during which data is lost after an attack. Stated differently, it's the time between the most recent backup of the healthy state of data and the time of the attack. The RPOs for each of the protected services are summarized in the following table.

| Type | RPO for 0-14 days in the past | RPO beyond 14 days in the past |
| --- | --- | --- |
| Full OneDrive account and full SharePoint site restore | 10 minutes | One week, through the configured recovery window of up to 10 years |
| Exchange Online | 10 minutes | 10 minutes |
| File and folder restore in SharePoint and OneDrive | \(Roughly\) Daily | One week |
| Entra Premium \(preview\) | One day | One day \(up to 30 days\) |

For Exchange Online, the 10-minute RPO doesn't extend the configured recovery window. Recovery points older than the rolling retention cutoff are unavailable. For a 365-day example showing which 10-minute point you can select at the boundary, see [When do Exchange Online recovery points expire?](https://learn.microsoft.com/en-us/microsoft-365/backup/backup-faq?view=o365-worldwide#when-do-exchange-online-recovery-points-expire).

For full OneDrive account and SharePoint site restores, available recovery points depend on the configured recovery window and the backup history accumulated since protection began. Increasing the recovery window doesn't create older recovery points or recover points that have already expired. For configuration options, see [Configure the backup recovery window](https://learn.microsoft.com/en-us/microsoft-365/backup/backup-view-edit-policies?view=o365-worldwide#configure-the-backup-recovery-window).

Granular file and folder restore is available only for recovery points within the most recent 14 days. The restore points are roughly daily, but may align only to weekly restore points within that 14-day window in rare cases. Recovery points older than 14 days support full OneDrive account or SharePoint site restores only. Configuring a longer recovery window doesn't extend granular restore availability.

Note

You can also use PowerShell cmdlets to perform these operations by following these steps:

1. Go to the [Microsoft 365 Backup Storage Graph APIs](https://learn.microsoft.com/en-us/graph/api/backuprestoreroot-post-onedriveforbusinessrestoresessions) documentation for the specific action you want to perform-for example, restoring data for OneDrive.
2. Scroll to the **Example request** section and select the **PowerShell** tab.
3. Install the Microsoft.Graph.BackupRestore module as shown in the example.
4. Run the provided PowerShell command in an Admin PowerShell session to execute the desired action.

## Restore data from backup for OneDrive, SharePoint, Exchange, and Entra

Select the **OneDrive**, **SharePoint**, **Exchange**, or **Entra** tab for steps to restore data from backup for that product.

- [OneDrive](#tabpanel_1_onedrive)
- [SharePoint](#tabpanel_1_sharepoint)
- [Exchange](#tabpanel_1_exchange)
- [Entra](#tabpanel_1_entra)

### Option 1: Full OneDrive account restore

Note

We recommend choosing an express restore point for full account or site restores, as it provides the fastest restore experience. Express restore is currently only relevant for SharePoint and OneDrive.

Note

For granular file and folder restore, go to **Option 2: Selected content only** below

Follow these steps to restore data backed up for OneDrive.

1. In the Microsoft 365 admin center, on the **Microsoft 365 Backup** page, in the **OneDrive** section, select **Restore**.
2. On the **Select type of content** page, **OneDrive accounts** is preselected. Select **Next**.

   ![Screenshot showing the Select type of content page with OneDrive accounts selected.](https://learn.microsoft.com/en-us/microsoft-365/media/m365-backup/backup-onedrive-select-type.png?view=o365-worldwide)
3. From the list of backed up OneDrive accounts, select the accounts to restore, and then select **Next**.
4. On the **Select the date and time** page, select the date and time from which you want to restore the content.

   ![Screenshot showing the Select the date and time page for OneDrive.](https://learn.microsoft.com/en-us/microsoft-365/media/m365-backup/backup-onedrive-select-date-time.png?view=o365-worldwide)

   Choose a recommended restore point from **Select a faster restore point**, which offers a faster restore compared to standard restore points.

   ![Screenshot showing the Select a faster restore point option for OneDrive.](https://learn.microsoft.com/en-us/microsoft-365/media/m365-backup/backup-onedrive-select-faster-restore.png?view=o365-worldwide)

   Backup restores the closest backed up content *before* the specified date and time. Select **Next**.

   For example, assume backup is taken October 2, 2024, 8:00 AM and October 2, 10:00 AM PST. If you select date and time as October 2, 2024, 9:00 AM PST, Microsoft 365 Backup will restore the OneDrive and its content to its state on October 2, 2024, 8:00 AM PST.
5. On the **Confirm restore points** page, you see a list of available express restore points that restore with better performance than nonexpress restore points. We highly recommend that you choose an express restore point all else equal.

   ![Screenshot showing the Confirm restore points page for OneDrive.](https://learn.microsoft.com/en-us/microsoft-365/media/m365-backup/backup-onedrive-confirm-restore.png?view=o365-worldwide)
6. Confirm the restore point in time to which the data will be restored from backup. If the restore point is correct, select **Next**.

   Restoring a OneDrive to a prior point in time, if restored to the same URL, overwrites the OneDrive-scoped metadata and the content of the OneDrive to match the exact state at the prior point in time. If restored to a new URL, the content and OneDrive-scoped metadata will be restored to that prior point in time in the new URL.
7. On the **Select another backup** panel, choose another backup for the account selected, if needed.

   ![Screenshot showing the Select another backup panel for OneDrive.](https://learn.microsoft.com/en-us/microsoft-365/media/m365-backup/backup-onedrive-select-another-backup.png?view=o365-worldwide)
8. On the **Choose destination** page, selected OneDrive accounts can be restored by choosing either the **Replace accounts with backups** or **Create new SharePoint sites and restore to them** option.

   ![Screenshot showing the Select destination page and options for OneDrive.](https://learn.microsoft.com/en-us/microsoft-365/media/m365-backup/backup-onedrive-set-destination.png?view=o365-worldwide)

   a. **Replace accounts with backups**. The entire OneDrive is replaced by the backed-up version chosen based on the restore point. File and folder permissions are also reverted to the selected date and time.

   b. **Create new SharePoint sites and restore to them**. The entire OneDrive is restored to a new SharePoint site. You can then copy or move data into the original OneDrive to create a roll-forward type of restore and avoid overwriting currently healthy data.  
     
   When you restore using this option, the new site URL has an "R" followed by a number concatenated to the end. For example, if the original URL was `https://contoso-my.sharepoint.com/personal/user1_contoso_com` the restored site could be `https://contoso-my.sharepoint.com/personal/user1_contoso_comR0`. The number at the end increments to avoid URL name conflicts up to 1,000 total restores. After that you should delete some of those new URLs to clear namespace for future new-URL restores.
9. On the **Review and Finish** page, review and finish all your choices. If everything looks as you want it, select **Restore OneDrive accounts**.

   ![Screenshot showing the Review and finish page for OneDrive.](https://learn.microsoft.com/en-us/microsoft-365/media/m365-backup/backup-onedrive-review-finish.png?view=o365-worldwide)

### Option 2: Selected content only

Use this option to perform a restore of only selected files and folders from a protected OneDrive account's restore point within the most recent 14 days. Recovery points older than 14 days support full account restore only. In the Microsoft 365 admin center, on the **Microsoft 365 Backup** page, in the **OneDrive** section, select **Restore**. In this flow, the **Restore specific files or folders** option gives Microsoft 365 Backup admins the capability to restore a subset of the account's files and folders from a specific restore point.

Important

To use this feature, users must be assigned the **SharePoint Backup Admin role**.

![Screenshot that shows the granular restore step selection.](https://learn.microsoft.com/en-us/microsoft-365/backup/media/backup-restore-data/granular-restore-step-selection.png?view=o365-worldwide)

1. Start by selecting the protected OneDrive account you wish to restore from the list of backed up OneDrive accounts and then select **Next**.
2. On the next page, select a date within the most recent 14 days from which you want to restore files and folders. If no restore point is available for the selected date, you will be prompted to confirm selection of the nearest available restore point within that 14-day window.
3. In the **Content** section, you may be prompted to select the subsite and document library you wish to browse. If there are multiple document libraries to choose from, then you can utilize the **Search** box to identify the desired document library.
4. In the **Select files & folders** section, you will be able to traverse the folder hierarchy until you reach the folder from which you wish to restore. Clicking on the folder's title will enter that folder, while checking the checkbox will select it for restore.

   ![Screenshot that shows the GR selection step.](https://learn.microsoft.com/en-us/microsoft-365/backup/media/backup-restore-data/gr-selection-step.png?view=o365-worldwide)

   The search bar, which is visible only when you are at the root of the document library, can be used to find any matching files or folders within that document library.

   ![Screenshot that shows the GR search step.](https://learn.microsoft.com/en-us/microsoft-365/backup/media/backup-restore-data/gr-search.png?view=o365-worldwide)

   Note

   You can only restore files and folders selected from a single folder in the hierarchy. Browsing to other folders will clear your selected items.
5. Once you have selected your desired files and folders, click **Next** to move to the **Choose destination** step before restoring.
6. On the **Choose destination** page, selected files and folders can be restored by choosing either the **Create a new folder and restore to it** or **Restore to the original location** option.

   ![Screenshot showing the Select destination page and options for OneDrive granular restore.](https://learn.microsoft.com/en-us/microsoft-365/media/m365-backup/backup-gr-destination-options-odb.png?view=o365-worldwide)

   a. **Create a new folder and restore to it**. A new folder ‘Restored Items - YYYY-MM-DD HH:MM’, with the time and date in Coordinated Universal Time \(UTC\) time zone will be created in the root of the document library of the selected items.

   b. **Restore to the original location**. The files and folders would be restored in-place. Permissions are inherited from the destination folder. Item-level permissions aren’t restored. If an item with the same name already exists in the original location, then customer can choose from the 3 options.
7. On the **Review and Finish** page, review and finish all your choices. If everything looks as you want it, select **Start restoration**.

### Option 1: Full SharePoint site restore

Note

We recommend choosing an express restore point for full account or site restores, as it provides the fastest restore experience. Express restore is currently only relevant for SharePoint and OneDrive.

Note

For granular file and folder restore, go to **Option 2: Selected content only** below

Follow these steps to restore data backed up for SharePoint.

1. In the Microsoft 365 admin center, on the **Microsoft 365 Backup** page, in the **SharePoint** section, select **Restore**.
2. On the **Select type of content** page, you see **SharePoint site content** preselected. Select **Next**.

   ![Screenshot showing the Select type of content page with SharePoint site content selected.](https://learn.microsoft.com/en-us/microsoft-365/media/m365-backup/backup-sharepoint-select-type.png?view=o365-worldwide)
3. From the list of backed up SharePoint sites, select the sites to restore, and then select **Next**.
4. On the **Select the date and time** page, select the date and time from which you want to restore the content.

   ![Screenshot showing the Select the date and time page for SharePoint.](https://learn.microsoft.com/en-us/microsoft-365/media/m365-backup/backup-sharepoint-select-date-time.png?view=o365-worldwide)

   Choose a recommended restore point from **Select a faster restore point**, which provides a faster restore compared to standard restore points. We recommend choosing a fast restore point because it can restore faster for single site restores, especially smaller ones \(on the order of 10 to 120 minutes on average\).

   ![Screenshot showing the Select a faster restore point option for SharePoint.](https://learn.microsoft.com/en-us/microsoft-365/media/m365-backup/backup-sharepoint-select-faster-restore.png?view=o365-worldwide)

   Backup restores the closest backed up content *before* the specified date and time. Select **Next**.

   For example, assume backup is taken October 2, 2024, 8:00 AM and October 2, 2024, 10:00 AM PST. If you select date and time as October 2, 2024, 9:00 AM PST, Microsoft 365 Backup will restore the site and its content to the state present on October 2, 2024, 8:00 AM PST.
5. On the **Confirm restore points** page, you see a list of available express restore points that restore with better performance than nonexpress restore points. We highly recommend that you choose an express restore point all else equal.

   ![Screenshot showing the Confirm restore points page for SharePoint.](https://learn.microsoft.com/en-us/microsoft-365/media/m365-backup/backup-sharepoint-confirm-restore.png?view=o365-worldwide)
6. Confirm the restore point in time to which the data will be restored from backup. If the restore point is correct, select **Next**.

   Restoring a SharePoint site to a prior point in time, if restored to the same URL, overwrites the SharePoint-scoped metadata and the content of the SharePoint site to match the exact state at the prior point in time. If restored to a new URL, the content and SharePoint-scoped metadata will be restored to that prior point in time in the new URL.
7. On the **Select another backup** panel, choose another backup for the site selected, if needed.

   ![Screenshot showing the Select another backup panel for SharePoint.](https://learn.microsoft.com/en-us/microsoft-365/media/m365-backup/backup-sharepoint-select-another-backup.png?view=o365-worldwide)
8. On the **Choose destination** page, selected SharePoint sites can be restored by choosing either the **Replace sites with backups** or **Create new sites from backups** option.

   ![Screenshot showing the Select destination page and options for SharePoint.](https://learn.microsoft.com/en-us/microsoft-365/media/m365-backup/backup-sharepoint-set-destination.png?view=o365-worldwide)

   a. **Replace sites with backups**. The entire original site is replaced by the backed-up version chosen based on the restore point. File and folder permissions and all metadata states are also reverted to the selected date and time.

   b. **Create new sites from backups**. The entire site is restored to a new SharePoint site. You can then copy or move data into the original site or a different site to create a roll-forward type of restore and avoid overwriting currently healthy data.  
     
   When you restore using this option, the new site URL has an "R" followed by a number concatenated to the end. For example, if the original URL was `https://contoso.sharepoint.com/sites/originalSite` the restored site could be `https://contoso.sharepoint.com/sites/originalSiteR0`. The number at the end increments to avoid URL name conflicts up to 1,000 total restores. After that you should delete some of those new URLs to clear namespace for future new-URL restores.
9. On the **Review and Finish** page, review and finish your choices. If everything looks as you want it, select **Restore sites**.

   ![Screenshot showing the Review and finish page for SharePoint.](https://learn.microsoft.com/en-us/microsoft-365/media/m365-backup/backup-sharepoint-review-finish.png?view=o365-worldwide)

### Option 2: Selected content only

Use this option to perform a restore of only selected files and folders from a protected SharePoint site's restore point within the most recent 14 days. Recovery points older than 14 days support full site restore only. In the Microsoft 365 admin center, on the **Microsoft 365 Backup** page, in the **SharePoint** section, select **Restore**. In this flow, the **Restore specific files or folders** option gives Microsoft 365 Backup admins the capability to restore a subset of the site's files and folders from a specific restore point.

Important

To use this feature, users must be assigned the **SharePoint Backup Admin role**.

![Screenshot that shows the granular restore step selection.](https://learn.microsoft.com/en-us/microsoft-365/backup/media/backup-restore-data/granular-restore-step-selection.png?view=o365-worldwide)

1. Start by selecting the protected SharePoint site you wish to restore from the list of backed up SharePoint sites and then select **Next**.
2. On the next page, select a date within the most recent 14 days from which you want to restore files and folders. If no restore point is available for the selected date, you will be prompted to confirm selection of the nearest available restore point within that 14-day window.
3. In the **Content** section, you may be prompted to select the subsite and document library you wish to browse. If there are multiple document libraries to choose from, then you can utilize the **Search** box to identify the desired document library.
4. In the **Select files & folders** section, you will be able to traverse the folder hierarchy until you reach the folder from which you wish to restore. Clicking on the folder's title will enter that folder, while checking the checkbox will select it for restore.

   ![Screenshot that shows the GR selection step.](https://learn.microsoft.com/en-us/microsoft-365/backup/media/backup-restore-data/gr-selection-step.png?view=o365-worldwide)

   The search bar, which is visible only when you are at the root of the document library, can be used to find any matching files or folders within that document library.  ![Screenshot that shows the GR search step.](https://learn.microsoft.com/en-us/microsoft-365/backup/media/backup-restore-data/gr-search.png?view=o365-worldwide)
5. Once you have selected your desired files and folders, click **Next** to move to the **Choose destination** step before restoring.
6. On the **Choose destination** page, selected files and folders can be restored by choosing either the **Create a new folder and restore to it** or **Restore to the original location** option.

   ![Screenshot showing the Select destination page and options for SharePoint granular restore.](https://learn.microsoft.com/en-us/microsoft-365/media/m365-backup/backup-gr-destination-options-spo.png?view=o365-worldwide)

   a. **Create a new folder and restore to it**. A new folder ‘Restored Items - YYYY-MM-DD HH:MM’, with the time and date in Coordinated Universal Time \(UTC\) time zone will be created in the root of the document library of the selected items.

   b. **Restore to the original location**. The files and folders would be restored in-place. Permissions are inherited from the destination folder. Item-level permissions aren’t restored. If an item with the same name already exists in the original location, then customer can choose from the 3 options.
7. On the **Review and Finish** page, review and finish all your choices. If everything looks as you want it, select **Start restoration**.

Note

Items moved to the Deleted Items folder won't be restored by Microsoft 365 Backup. Mailbox users can recover these items themselves by moving them back to the Inbox from the Deleted Items folder. Only mailbox items that were changed, deleted to the Recoverable Items folder, or purged can be restored.

For more information, see the [Considerations when using restore](#considerations-when-using-restore) section later in this article.

Microsoft 365 Backup restores deleted or modified mailbox items from the selected prior point in time. Items that remain unchanged in the primary mailbox are compared to that prior point in time, and new items since that prior point in time aren't restored, reverted, or overwritten. This is true whether an in-place or new-folder restore is conducted and is done to prevent excessive operations that might overload your mailbox and its associated storage allocation.

Follow these steps to restore data backed up for Exchange.

1. In the Microsoft 365 admin center, on the **Microsoft 365 Backup** page, in the **Exchange** section, select **Restore**.
2. On the **Select type of content** page, you see **Exchange mailbox content \(emails, notes, contacts, calendars, and tasks\)** preselected. Select **Next**.
3. From the list of backed up Exchange accounts, select the accounts to restore, and then select **Next**.
4. On the **Content scope** page, you see two options to choose from:

   - [Option 1: All emails, notes, contacts, calendars, and tasks](#option-1-all-emails-notes-contacts-calendars-and-tasks)
   - [Option 2: Selected content only](#option-2-selected-content-only)

### Option 1: All emails, notes, contacts, calendars, and tasks

1. Use this option to perform a full mailbox restore of all modified and deleted items. On the **Content scope** page, the **All emails, notes, contacts, calendars, and tasks** option will restore all modified or deleted emails, notes, contacts, and tasks, and calendar items for that user account to the specified time and date. Select **Next**.

   ![Screenshot showing the Content scope page with the All emails, notes, contacts, calendars, and tasks option selected.](https://learn.microsoft.com/en-us/microsoft-365/media/m365-backup/backup-exchange-content-scope-all.png?view=o365-worldwide)

   For example, the last time the end user remembers seeing their mailbox in a "good state" was October 2, 2024, 8:00 AM. However, on October 2, 2024, 9:00 AM they saw all of their emails were encrypted \(possible ransomware attack\), choose the last known good time as October 2, 2024, 8:00 AM.
2. Confirm the restore point in time to which the data will be restored from backup. The page informs you whether there are any backups to restore from the Last known good \(LKG\) time chosen. If you see no errors, you can proceed. If there are errors, you can choose another LKG time. Select **Next**.
3. The destination of restored items can be chosen from two options, then select **Next**.

   a. **Create a new folder for the backups** where the content will be restored to a newly created folder named *Recovered Items YYYY-DD-MM, HH:MM*.

   b. **Replace mailbox items with backups** where current version of the item will be overwritten by the restored content.
4. On the **Review and finish** page, review and finish all your choices. If everything looks as you want it, select **Restore user mailboxes**.
5. Track the progress of your newly created task on the **Restoration tasks** tab.

### Option 2: Selected content only

1. Use this option to perform a partial mailbox restore based on specific search criteria. On the **Content scope** page, the **Selected content only** option gives the admin the ability to do a granular restore \(not full mailbox restore\).

   ![Screenshot showing the Content scope page with the Selected content only option selected.](https://learn.microsoft.com/en-us/microsoft-365/media/m365-backup/backup-exchange-content-scope-selected.png?view=o365-worldwide)

   You can filter the search for items based on the following options:

   - Time range
   - Sender
   - Recipient
   - Has attachment
   - Subject
   - Content type


   Choose the time range, then filter on the values for your granular search to find matching items.


   Note


   This option is intended to restore specific content and is limited to restoring 1000 items at a time. If you receive an error that too many items were returned, adjust or add to your search filters to be more specific.

2. Confirm the restore point in time to which the data will be restored from backup. If the restore point is what you want, select **Next**.
3. The destination of restored items can be chosen from two options, then select **Next**.

   a. **Restore to a new folder** where the content will be restored to a newly created folder named *Recovered Items YYYY-MM-DD, HH:MM*.

   Example:

   ![Screenshot showing an example of newly create folder where content has been restored.](https://learn.microsoft.com/en-us/microsoft-365/media/m365-backup/backup-restore-to-new-folder.png?view=o365-worldwide)

   b. **Restore in place** where the current version of the item will be overwritten by the restored content.
4. On the **Review and Finish** page, review and finish all your choices. If everything looks as you want it, select **Restore user mailboxes**.
5. Track the progress of your newly created task on the **Restoration tasks** tab.

Microsoft Entra Backup and Recovery Premium \(preview\), enabled through Microsoft 365 Backup, restores deleted or modified Entra directory objects to a previously known-good state. It includes restoring, soft-deleting, and updating supported objects and attributes.

Key details:

- A recovery ID identifies the recovery job.
- Premium retains up to 30 days of daily backups. Backup history accumulates after each daily backup cycle. The Standard plan, included with Microsoft Entra ID P1 or P2, retains up to seven days. For plan differences and what happens when Premium stops, see [Microsoft Entra Backup and Recovery plans](https://learn.microsoft.com/en-us/entra/backup/backup-recovery-plans).
- Backups are created automatically once per day. Only retained backups are available for recovery and for generating difference reports.
- Only one recovery runs at a time. If another job \(recovery job or difference report\) is already running, you must wait for it to complete or cancel it before starting a new one.
- **Recovery History** shows completed and in-progress recovery jobs. Recovery-job history retention is separate from the retention of backups and isn't determined by Premium's 30-day backup recovery window. For current recovery-history retention and detailed instructions, see [Recover objects using Microsoft Entra Backup and Recovery](https://learn.microsoft.com/en-us/entra/backup/recover-objects).
- Audit logs record all recovery actions.
- Hard deleted Entra objects cannot be recovered by this approach. A separate functionality of [hard delete protection](https://learn.microsoft.com/en-us/entra/backup/configure-hard-deletion-protection) has been released \(preview\) to prevent hard deletion of the Entra objects.

Follow these steps to restore data backed up for Exchange.

1. In the Microsoft 365 admin center, on the **Microsoft 365 Backup** page, in the **Entra** section, select **Restore**.

   ![Screenshot of the Microsoft 365 Backup page.](https://learn.microsoft.com/en-us/microsoft-365/backup/media/backup-restore-data/image.png?view=o365-worldwide)
2. You will be redirected to the **Backup and recovery** page in the [Microsoft Entra admin center](https://entra.microsoft.com/).

   ![Screenshot of the backup and Recovery page.](https://learn.microsoft.com/en-us/microsoft-365/backup/media/backup-restore-data/image1.png?view=o365-worldwide)
3. Use the following options to perform the recovery:

   1. **Difference Reports**: Create and review reports that compare a backup with the current tenant state. Initiate a recovery operation based on the difference report. You may optionally choose to recover directly as well but it is highly recommended to use the difference reports to view changes prior to initiating the recovery operation.
   2. **Recovery History**: View completed and in-progress recovery operations for your tenant.

4. [Create and review difference reports](https://learn.microsoft.com/en-us/entra/backup/create-review-difference-reports) and [Recover objects](https://learn.microsoft.com/en-us/entra/backup/recover-objects) cover detailed steps to create difference reports and perform recovery.
5. [Difference reports](https://learn.microsoft.com/en-us/entra/backup/backup-difference-report-recovery-model) and [Recovery scope](https://learn.microsoft.com/en-us/entra/backup/scope-supported-objects-limitations) cover all the concepts and details about the difference reports, recovery scope, recovery model, recovery limitations and recoverable properties.

## Multi-geo environments

Microsoft 365 Backup supports restoring sites and user accounts from both central and satellite locations if the multi-geo feature is enabled on your tenant. This lets you:

- View sites or accounts from all the geos while selecting sites or accounts during the restore operation.
- Add or remove sites or accounts from all the geos during the restore operation.

Microsoft 365 Backup supports the backup and restoration of any site and user account even if that site or user account has moved from one geo to another geo. If the site or user account has moved to a new geo, and you're restoring data from a prior point back in time when the site or user account was in older geo, then the restored site or user account will be available in the new geo.

Note

After a multi-geo move, a OneDrive account and SharePoint site will only be able to restore to the weekly restore points until an enhancement is deployed \(enhancement coming soon\).

## Considerations when using restore

- OneDrive and Sharepoint

  - Site search is case-sensitive and is a prefix-type search.
  - OneDrive accounts and SharePoint sites being restored to a prior point in time aren't locked in a read-only state. Therefore, users might not realize their current edits will be imminently rolled back and lost.
  - For restores to a new URL, it might take up to 15 minutes for the destination URL to be displayed in the tool once a SharePoint site or OneDrive account restore to a new URL session completes.
  - A OneDrive account or SharePoint site that is under the strict SEC 17a-4\(f\) hold policy will fail any in-place restores so as to honor that immutability promise. For sites under that type of hold, you have to restore to a new URL or remove the hold. Any other type of preservation hold that doesn't have a strict admin lockout allows an in-place restore. Restoring these types of sites as the preservation hold library will be reverted to the prior point in time. A new URL restore is recommended for that type of site as the cleanest option.
  - OneDrive accounts and SharePoint sites that undergo the following types of changes won't be undoable via restore: tenant rename, tenant move, and site URL change.
  - SharePoint sites that utilize Term Store term sets will restore, but the terms will not restore to their previous states. Terms will retain their current state when the site itself is restored by Microsoft 365 Backup if the site is restored to the same URL. If the site is restored to a new URL, the term store will not be copied to the new location.

    - Granular restore for SharePoint doesn't support restoring content from IRM-enabled document libraries or locked SharePoint sites.
    - OneDrive accounts and SharePoint sites being restored to a new URL have a read-only lock on that new URL. The [Global Administrator](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference#global-administrator) can download documents or remove the read-only lock manually.

      Important

      Microsoft recommends that you use roles with the fewest permissions. Using roles with the fewest permissions helps improve security for your organization. Global Administrator is a highly privileged role that should be limited to emergency scenarios when you can't use an existing role. For more information, see [About administrator roles in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-365/admin-center/about-admin-roles).

- Exchange

  - Mailbox draft items aren't backed up or restorable.
  - For calendar item restore, restoring organizer copy doesn't automatically make attendee copies catch up, it only allows future updates by organizer to work for all users added on the calendar item.
  - Only mailbox items that were changed, deleted to the Recoverable Items folder, or purged can be restored. Learn more about the [Recoverable Items folder in Exchange Online](https://learn.microsoft.com/en-us/exchange/security-and-compliance/recoverable-items-folder/recoverable-items-folder).
  - Items moved to the Deleted Items folder won't be restored by Microsoft 365 Backup. Mailbox users can recover these items themselves by moving them back to the Inbox from the Deleted Items folder.
  - When choosing to "Replace mailbox items with backups," items are restored to the original location in the user's Inbox. The only exception to this is if an item was edited while in the Deleted Items folder, as this creates a new version of an item where its original location is the Deleted Items folder.
  - If the parent folder of an item has been deleted, the item will be restored to a newly created folder named *Recovered Items YYYY-MM-DD, HH:MM*.
  - Mailbox items can only be restored to the current mailbox. They cannot be restored to another mailbox.

- All

  - Restore session history is retained for 366 days.
  - Abusive restore actions aren't permitted. You should limit restores for testing purposes to no more than twice a month per protection unit. Restores for real recovery purposes aren't limited.
  - The restore point frequency dictates the points in time from which you can recover a prior state of your data. Restore points start being generated when you create the backup policy for a given OneDrive account, SharePoint site, or Exchange Online mailbox. For Exchange Online, restore points are available for 10 minutes for the configured recovery window. For full OneDrive account and SharePoint site restores, recovery points are available every 10 minutes for the prior two weeks, and weekly beyond two weeks through the configured recovery window of up to 10 years. Only recovery points that have been generated and haven't expired are available. Based on the backup frequency setting previously described, the following example highlights what is possible.

    - Megan, the Backup admin, creates a policy for the SharePoint site "HR Hub" on February 1, 2024, at 8:00 AM PST. At 10:00 AM PST, Megan has the option of rolling back the state of the site to any 10-minute period between 8:00 AM and 10:00 AM PST.
    - On April 1, 2024, Megan has the option to roll back the site to any 10-minute period in the prior 14 days \(that is, any 10-minute period between March 18 and the current date-time\). If Megan wants to choose an earlier prior point in time, she would need to choose March 15, 8, or 1, and so on, back through February 1. As backup history accumulates, weekly recovery points remain available through the configured recovery window, up to 10 years. Megan can't restore to a point before protection began or to a recovery point that has already expired.
    - Megan then adds a user’s mailbox to the policy on February 1, 2024, at 11:00 AM PST. Megan has the option of restoring modified or deleted items from that user's mailbox to any 10-minute period during the entire recovery window.

  - Users whose Microsoft Entra ID has been deleted will be displayed as blank lines in the restore picker experience for OneDrive and Exchange Online since those users no longer exist in the environment. Rest assured, their historical backups still exist in the Backup tool, but some [special handling is needed to restore them](https://learn.microsoft.com/en-us/microsoft-365/backup/backup-faq?view=o365-worldwide#what-is-the-service-recovery-point-objective).

    - To restore a OneDrive account and Exchange mailbox for a user who is deleted from Microsoft Entra ID, use this instruction:

      Note

      Deleted users appear as "–" in the user interface because the user doesn't exist in the tenancy. However, the backups and associated restore points are retained for the full recovery window from when a given restore point was originally created.

      If the user has been deleted within the past 30 days, the best option is to restore the user based on instructions found at [Restore a user in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-365/identity/restore-user). Once the user is reconstituted, the name reappears in the Backup tool restore experience, and the rest of the experience will work as normal.

      If the user was deleted within the past 30 days, the user is in a soft-deleted state. The best option is to recover the user based on instructions found at [Restore a user in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-365/identity/restore-user). Once the user is recovered, the rest of the restore experience will work as normal.

      For OneDrive, you can restore the OneDrive to the original URL or a new URL. At that time, the OneDrive is in an "orphaned" state. To connect the OneDrive to a user, see [Fix site user ID mismatch in SharePoint or OneDrive](https://learn.microsoft.com/en-us/sharepoint/troubleshoot/sharing-and-permissions/fix-site-user-id-mismatch).

      For Exchange, if the user account is permanently/hard deleted, Microsoft 365 Backup retains the inactive mailbox while the backup policy remains in effect. To recover the inactive mailbox, follow the guidance at [Recover an inactive mailbox](https://learn.microsoft.com/en-us/purview/recover-an-inactive-mailbox) to convert the inactive mailbox to a new, active mailbox. Once the inactive mailbox is recovered, add the new user to the backup policy to access backups from the recovered mailbox. The original, now deleted user can then be removed from the backup policy. Only the [Recover an inactive mailbox](https://learn.microsoft.com/en-us/purview/recover-an-inactive-mailbox) process is supported. The [Restore an inactive mailbox](https://learn.microsoft.com/en-us/purview/restore-an-inactive-mailbox) process does not preserve the backup data from the old mailbox.

      If you receive an error stating "The ExternalDirectoryObjectID of this inactive mailbox still exists," the user was deleted less than 30 days ago. In this case, restore the user based on instructions found at [Restore a user in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-365/identity/restore-user).
