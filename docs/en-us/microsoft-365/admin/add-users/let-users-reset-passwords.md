<!-- Source: https://learn.microsoft.com/en-us/microsoft-365/admin/add-users/let-users-reset-passwords?view=o365-worldwide -->
<!-- Sitemap-Last-Modified: 2026-01-05 -->

# Let users reset their own passwords

Check out all of our small business content on [Small business help & learning](https://go.microsoft.com/fwlink/?linkid=2224585).

Check out [Microsoft 365 small business video help](https://go.microsoft.com/fwlink/?linkid=2197659) on YouTube.

This article is for people who set password expiration policy for a business, school, or nonprofit. You can let people use the [self-service password reset tool](https://go.microsoft.com/fwlink/p/?LinkId=522677) so you don't have to reset passwords for them. Less work for you!

To complete these steps, you must be a [password administrator](https://learn.microsoft.com/en-us/microsoft-365/admin/admin-center/about-admin-roles?view=o365-worldwide).

## Before you begin

- Self-service password reset is included with any Microsoft 365 business, education, or nonprofit paid plan. It doesn't work with Microsoft 365 trial.
- Self-service password reset uses Azure. There's no extra charge to turn on self-service password reset.
- If you're using Active Directory on premises, you can set up self-service password reset, but it requires a paid subscription to Microsoft Entra ID P1 or P2.

## Watch: Let users reset their own passwords

Check out this video and others on our [YouTube channel](https://go.microsoft.com/fwlink/?linkid=2198214).

<iframe src="https://learn-video.azurefd.net/vod/player?id=97a8f9fb-6e3c-4432-beca-3f8233c3d6dc" allowfullscreen="true" data-linktype="external" frameborder="0"></iframe>

## Steps: Let people reset their own passwords

1. In the [Microsoft 365 admin center](https://admin.cloud.microsoft/), in the left navigation pane, select **Settings** > **Org settings**, and then select the **Security & privacy** tab. \(Or, use this link to open that tab: [Security & privacy](https://go.microsoft.com/fwlink/p/?linkid=2072756)\).
2. Select **Self-service password reset**, and then select **Go to the Azure portal to turn on self-service password reset**.

   [![Screenshot showing self-service password reset flyout.](https://learn.microsoft.com/en-us/microsoft-365/admin/add-users/media/let-users-reset-passwords/self-service-password-reset.png?view=o365-worldwide)](https://learn.microsoft.com/en-us/microsoft-365/admin/add-users/media/let-users-reset-passwords/self-service-password-reset.png?view=o365-worldwide#lightbox)

   This option takes you to the Password reset page in the Microsoft Entra admin center.
3. On the **Password reset \| Properties** page, select an option, such as **All** or **Selected**.

   [![Screenshot showing password reset properties options.](https://learn.microsoft.com/en-us/microsoft-365/admin/add-users/media/let-users-reset-passwords/password-reset-properties.png?view=o365-worldwide)](https://learn.microsoft.com/en-us/microsoft-365/admin/add-users/media/let-users-reset-passwords/password-reset-properties.png?view=o365-worldwide#lightbox)

   If you choose **Selected**, specify groups to enable self-service password reset.
4. Select **Save**.
5. To specify authentication methods for users, see [Manage authentication methods for Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-methods-manage).

## Related content

- [Set the password expiration policy for your organization](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/set-password-expiration-policy)
- [Microsoft 365 Business training videos](https://go.microsoft.com/fwlink/?linkid=2197659) \(link page\)
- [Microsoft Entra authentication documentation](https://learn.microsoft.com/en-us/entra/identity/authentication/)
