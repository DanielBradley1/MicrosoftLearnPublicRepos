<!-- Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/github-cloud-knowledge-troubleshooting -->
<!-- Sitemap-Last-Modified: 2026-03-19 -->

# Troubleshoot issues with the GitHub Cloud Knowledge connector

The GitHub Cloud Knowledge Microsoft 365 Copilot connector enables organizations to index markdown and text files from GitHub repositories into Microsoft 365 Copilot and Microsoft Search experiences. This article provides troubleshooting information for common errors that you might encounter when deploying or managing the connector.

To verify GitHub configuration information to help troubleshoot errors, see [Set up the GitHub service for GitHub Cloud Knowledge connector ingestion](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/github-cloud-knowledge-admin-setup).

## GitHub Cloud Knowledge connector troubleshooting

The following table lists common errors and steps to resolve them:

| Error message or issue | Possible cause | Resolution |
| --- | --- | --- |
| **Authentication failed** — **OAuth \(Recommended\)** | Wrong GitHub account or missing app installation | [Verify that the active GitHub account is an owner of the target organization](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/github-cloud-knowledge-admin-setup#sign-in-to-the-github-account) and confirm that the Microsoft-managed app is installed in the target organization. Then select **Authorize** again. |
| **Authentication failed** — **Customized GitHub app \(installation\)** | Incorrect Client ID or private key | Verify that the Client ID and `.pem` file belong to the same installed GitHub App. See [Create credentials for the GitHub app](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/github-cloud-knowledge-admin-setup#create-credentials-for-the-github-app). |
| **Authentication failed** — **Customized GitHub app \(on behalf of user\)** \(deprecated\) | Incorrect client ID or client secret | Verify the Client ID and client secret for the GitHub App. If the secret is invalid, generate a new client secret in GitHub, update the existing connection in Microsoft 365, and authorize access again. Don't generate a client secret for either of the two new-connection options. |
| **SSO not supported** | The GitHub authorization flow doesn't support SSO sign-in during setup | For **OAuth \(Recommended\)**, if the organization owner uses an enterprise-managed account with SSO, have the owner [sign in through SSO](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/github-cloud-knowledge-admin-setup#sign-in-to-the-github-account) in the same browser profile before selecting **Authorize**. |
| **No data indexed** | The connector can't access the target repositories | Ask the GitHub organization owner to [verify repository access for the installed app](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/github-cloud-knowledge-admin-setup#verify-repository-access-for-the-installed-app) in the target organization. If GitHub restricts access by IP address, also [check the allow list](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/github-cloud-knowledge-admin-setup#configure-firewall-settings). |
| **Permission mapping errors** | GitHub identities not mapped to Microsoft Entra ID | Review the [identity mapping settings](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/github-cloud-knowledge-deployment#mapping-identities). Verify that the selected GitHub field matches the intended Microsoft Entra ID property. If direct mapping fails, apply regex transformations. |
| **Rate limit exceeded** | **OAuth \(Recommended\)** using a single account | Use separate user accounts for **OAuth \(Recommended\)** to avoid hitting GitHub rate limits. |
| **Case-sensitive search issues** | Repository and file names are case-sensitive | When using Index Browser or troubleshooting search results, be sure to match the casing for repository and file names. |

## Related content

- [GitHub Cloud Knowledge connector overview](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/github-cloud-knowledge-overview)
- [Deploy the GitHub Cloud Knowledge connector](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/github-cloud-knowledge-deployment)
