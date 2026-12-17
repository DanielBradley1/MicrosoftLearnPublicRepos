<!-- Source: https://learn.microsoft.com/en-us/entra/identity/hybrid/user-source-of-authority-overview -->
<!-- Sitemap-Last-Modified: 2026-09-24 -->

# Transfer user Source of Authority \(SOA\) to Microsoft Entra ID

Organizations are increasingly adopting a cloud-first approach to modernize their Identity and Access Management \(IAM\) solutions. For the road to the cloud initiative, Microsoft has [modeled five states of transformation](https://learn.microsoft.com/en-us/entra/architecture/road-to-the-cloud-posture#five-states-of-transformation) to align with customer business goals. Transitioning the Source of Authority \(SOA\) for users from on-premises Active Directory Domain Services \(AD DS\) to the cloud is a key step in this journey. This process, known as AD DS minimization, reduces the complexity of on-premises infrastructure by managing users directly in the cloud.

This article introduces the concept of user SOA, its benefits, and the scenarios it supports. It also outlines key considerations and prerequisites for IT administrators planning to shift user management to the cloud using Microsoft Entra ID. By using user SOA, organizations can manage the user lifecycle in the cloud with Microsoft Entra ID Governance. For users who still need access to on-premises resources, [provisioning from Microsoft Entra ID to Active Directory](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/overview-provision-entra-id-to-active-directory) can maintain the required AD account while Microsoft Entra ID remains the source of authority. For guidance on using user SOA for IT architects, see [Microsoft Entra cloud-first identity guidance](https://learn.microsoft.com/en-us/entra/identity/hybrid/guidance-it-architects-source-of-authority).

## Video: Microsoft Entra User Source of Authority

Check out this video for an introduction to SOA and how it can help you shift to the cloud:

<iframe src="https://www.youtube-nocookie.com/embed/QnY-D5bdh4Y" allowfullscreen="true" data-linktype="external" frameborder="0"></iframe>

## User SOA scenario

The next sections explain more details about the scenario that User SOA supports.

### Minimizing AD users and governing user lifecycle with Microsoft Entra ID Governance

**Scenario**: You modernized some or all your applications and removed the need to use AD DS users for access. For example, these applications now use user [claims with Security Assertion Markup Language \(SAML\)](https://learn.microsoft.com/en-us/entra/identity-platform/saml-claims-customization) or [OpenID Connect](https://learn.microsoft.com/en-us/entra/identity-platform/v2-protocols-oidc) from Microsoft Entra ID instead of federation systems such as AD FS. However, these apps still rely on the existing synched user to manage access. By implementing User SOA, you can edit the user in the cloud, remove the AD DS user completely, and govern the user through Microsoft Entra ID Governance capabilities.

[![Diagram that shows removing an AD DS user after transferring user SOA and governing the user through Microsoft Entra ID Governance.](https://learn.microsoft.com/en-us/entra/identity/hybrid/media/user-source-of-authority-overview/user-source-of-authority-minimization.png)](https://learn.microsoft.com/en-us/entra/identity/hybrid/media/user-source-of-authority-overview/user-source-of-authority-minimization.png#lightbox)

### Passwordless authentication of SOA transferred users

**Scenario**: You've transferred the SOA for users and want them to access both on-premises and cloud resources. Instead of removing the users from on-premises, use Cloud Kerberos Trust passwordless authentication to maintain their hybrid presence and access to on-premises resources.

Passwordless authentication methods, such as [Windows Hello for Business](https://learn.microsoft.com/en-us/windows/security/identity-protection/hello-for-business/configure) or [FIDO2 security keys](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-authentication-passkeys-fido2), let these users access on-premises and cloud resources. For example, users can access [Azure Files](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-introduction) through [Microsoft Entra Private Access](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-private-access). Verify multifactor authentication and Conditional Access requirements for the actual resource access path; passwordless sign-in alone doesn't establish enforcement for every on-premises request. **The user account must remain in Active Directory for this scenario to work**.

[![Diagram that shows passwordless authentication for a user whose SOA is managed in Microsoft Entra ID.](https://learn.microsoft.com/en-us/entra/identity/hybrid/media/user-source-of-authority-overview/passwordless-authentication-source-of-authority.png)](https://learn.microsoft.com/en-us/entra/identity/hybrid/media/user-source-of-authority-overview/passwordless-authentication-source-of-authority.png#lightbox)

### Provision users to Active Directory for Kerberos app access and lifecycle governance

**Scenario**: You transferred the SOA for users to Microsoft Entra ID, and those users still need to access on-premises applications that rely on Kerberos authentication while you govern their lifecycle from the cloud.

Configure [provisioning from Microsoft Entra ID to Active Directory](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/overview-provision-entra-id-to-active-directory). Microsoft Entra Cloud Sync provisions the cloud-managed user back into AD, so the AD account exists for Kerberos-based single sign-on. That account supports passwordless authentication, such as Windows Hello for Business or Cloud Kerberos Trust. Microsoft Entra ID remains the source of authority, and attribute changes flow to AD automatically. You can govern the user lifecycle through Microsoft Entra ID Governance while Cloud Sync maintains the AD account.

[![Diagram that shows provisioning SOA-converted users to Active Directory for Kerberos application access and lifecycle governance.](https://learn.microsoft.com/en-us/entra/identity/hybrid/media/user-source-of-authority-overview/provision-users-for-kerberos-access-and-governance.png)](https://learn.microsoft.com/en-us/entra/identity/hybrid/media/user-source-of-authority-overview/provision-users-for-kerberos-access-and-governance.png#lightbox)

### Keep access to LDAP applications with password writeback

**Scenario**: You transferred user SOA to Microsoft Entra ID, but users still need to sign in to applications that authenticate against on-premises AD with a password, such as Lightweight Directory Access Protocol \(LDAP\) bind applications.

Use Microsoft Entra Cloud Sync to provision the users to AD and [configure password writeback with self-service password reset \(SSPR\)](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/how-to-configure-password-writeback). Password changes in Microsoft Entra ID are written back to the provisioned AD account, while Microsoft Entra ID remains the source of authority. Keep the AD account for users who still need access to these applications.

## Prerequisites for transferring user SOA

Before you begin transferring the SOA for users in your organization, your environment must meet the following prerequisites:

- The Cloud HR system has been configured and successfully integrated with Microsoft Entra ID. Changes to users provisioned from the HR system should go directly Microsoft Entra ID. For more information, see: [Shift the configuration of users in provisioning from the HR system](https://learn.microsoft.com/en-us/entra/identity/hybrid/prepare-user-source-of-authority-environment#shift-the-configuration-of-users-in-provisioning-from-the-hr-system).
- No on-premises Exchange workloads. If you're currently using on-premises Exchange server, shift the users and mailboxes to the cloud and then remove on-prem-exchange. For more information, see: [Prepare your Microsoft Exchange setup](https://learn.microsoft.com/en-us/entra/identity/hybrid/prepare-user-source-of-authority-environment#prepare-your-microsoft-exchange-setup).
- Any authentication method works for cloud users. For Kerberos-based applications, use passwordless authentication, such as Windows Hello for Business with Cloud Kerberos Trust. The AD account provisioned by [provisioning to Active Directory](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/overview-provision-entra-id-to-active-directory) enables Kerberos single sign-on.
- For Windows Hello for Business access to on-premises Kerberos resources, use [cloud Kerberos trust](https://learn.microsoft.com/en-us/windows/security/identity-protection/hello-for-business/deploy/hybrid-cloud-kerberos-trust). This path isn't a prerequisite for password-based LDAP applications.
- If users need applications that authenticate against AD with a password, such as LDAP bind applications, [provision the users to AD and configure password writeback](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/how-to-configure-password-writeback). Without password writeback, these users need another supported authentication path before you transfer their SOA.
- If users use federated authentication through [Active Directory Federation Services \(AD FS\)](https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/ad-fs-overview), transferring SOA isn't supported.
- If your organization uses a third-party federation identity provider, you must manage the Active Directory account manually and maintain the password by using the third-party sync tool.

## Related content

- [Overview of provisioning from Microsoft Entra ID to Active Directory](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/overview-provision-entra-id-to-active-directory)
- [Configure User Source of Authority \(SOA\) in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/hybrid/how-to-user-source-of-authority-configure)
- [Prepare Your Environment for User SOA](https://learn.microsoft.com/en-us/entra/identity/hybrid/prepare-user-source-of-authority-environment)
