<!-- Source: https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-service-copilot-offerings?view=o365-worldwide -->
<!-- Sitemap-Last-Modified: 2026-12-15 -->

# Data Residency for Microsoft 365 Copilot Offerings

## Overview

Service documentation: [Microsoft 365 Copilot overview](https://learn.microsoft.com/en-us/microsoft-365-copilot/microsoft-365-copilot-overview) and [Data, Privacy, and Security for Microsoft 365 Copilot](https://learn.microsoft.com/en-us/microsoft-365-copilot/microsoft-365-copilot-privacy)

Capability Summary: Microsoft 365 Copilot is an AI-powered productivity tool that coordinates large language models \(LLMs\), content in Microsoft Graph, and the Microsoft 365 apps that you use every day, such as Word, Excel, PowerPoint, Outlook, and Teams. This integration provides real-time intelligent assistance, enabling users to enhance their creativity, productivity, and skills. The following applications provide the ability to interact with Microsoft 365 Copilot: Microsoft Word, Excel, PowerPoint, Loop, Outlook, Teams \(Chat, Meetings, Calls, Whiteboard\), and OneNote.

The content of interactions and the related semantic index with Microsoft 365 Copilot are stored at rest in the relevant [*Local Region Geography*](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-key-terms-definitions?view=o365-worldwide#table-12-key-terms-and-definitions).

[Microsoft 365 Copilot Chat](https://learn.microsoft.com/en-us/copilot/overview) \(formerly Microsoft Copilot for Entra account users\) offers secure, AI chat that adds pay-as-you-go agents.

## Data Residency Commitments Available for Microsoft 365 Copilot and Microsoft 365 Copilot Chat

### Product Terms

Required Conditions:

1. [*Tenant*](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-key-terms-definitions?view=o365-worldwide#table-12-key-terms-and-definitions) has a sign-up country/region included in Australia, Brazil, Canada, the European Union, France, Germany, India, Japan, Norway, Qatar, South Africa, South Korea, Sweden, Switzerland, the United Kingdom, the United Arab Emirates, or the United States.

**Commitment:**

*For current language, refer to the [Product Terms](https://www.microsoft.com/licensing/terms/product/PrivacyandSecurityTerms/all) and view the section titled "Location of Customer Data at Rest for Core Online Services."*

### Advanced Data Residency \(ADR\) add-on

Required Conditions:

1. *Tenant* has a sign-up country/region included in *Local Region Geography*.
2. *Tenant* has a valid Advanced Data Residency subscription for all users in the *Tenant*
3. For existing *Tenant* that has data stored in a [*Macro Region Geography*](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-key-terms-definitions?view=o365-worldwide#table-12-key-terms-and-definitions), the *Tenant* Global Admin must opt in to move the *Tenant* data into the *Local Region Geography*.
4. The Microsoft 365 Copilot subscription [*Customer Data*](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-key-terms-definitions?view=o365-worldwide#table-12-key-terms-and-definitions) is provisioned in *Local Region Geography*.

Important

Microsoft recommends that you use roles with the fewest permissions. This helps improve security for your organization. Global Administrator is a highly privileged role that should be limited to emergency scenarios when you can't use an existing role.

**Commitment:**

Refer to the [ADR data commitments page](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-adr-commitments?view=o365-worldwide#microsoft-365-copilot-and-microsoft-365-copilot-chat) to understand the specific [*Data at Rest*](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-key-terms-definitions?view=o365-worldwide#table-12-key-terms-and-definitions) commitments for Microsoft 365 Copilot. Examples of the committed data include:

- "Content of Interactions" such as the user's prompt and the response from Microsoft 365 Copilot or Microsoft 365 Copilot Chat, including citations to any information used to ground Microsoft 365 Copilot's response.

### Multi-Geo add-on

Required Conditions:

1. *Tenants* have a valid [*Multi-Geo*](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-key-terms-definitions?view=o365-worldwide#table-12-key-terms-and-definitions) subscription that covers all users assigned to a [*Satellite Geography*](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-key-terms-definitions?view=o365-worldwide#table-12-key-terms-and-definitions)
2. Customer must have an active Enterprise or CSP Partner Agreement.
3. Total purchased *Multi-Geo* units must be greater than 5% of the total eligible licenses in the *Tenant*.

**Commitment:** *Multi-Geo* capabilities in Microsoft 365 Copilot and Microsoft 365 Copilot Chat enable content of interactions with Microsoft 365 Copilot and Microsoft 365 Copilot Chat to be stored at rest in a specified *Macro Region Geography* or *Local Region Geography* location. Both Microsoft 365 Copilot and Microsoft 365 Copilot Chat use the [*Preferred Data Location \(PDL\)*](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-key-terms-definitions?view=o365-worldwide#table-12-key-terms-and-definitions) for users and groups to determine where to store data. If the *PDL* isn't set or is invalid, data is stored in the [*Tenant's Primary Provisioned Geography*](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-key-terms-definitions?view=o365-worldwide#table-12-key-terms-and-definitions) location. The [*Geography*](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-key-terms-definitions?view=o365-worldwide#table-12-key-terms-and-definitions) where the content of interactions with Microsoft 365 Copilot and Microsoft 365 Copilot Chat are stored is determined by the *PDL* of the user interacting with Microsoft 365 Copilot or Microsoft 365 Copilot Chat, respectively. This means that the storage of content of interactions for users in different regions will be based on their respective *PDL* configurations.

To find the current location of a user's content of interactions with Microsoft 365 Copilot by referencing the *PDL* configuration for that user. Refer to [Multi-Geo Testing](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-multi-geo-user-testing?view=o365-worldwide).

**Illustrative examples**

**Collaboration Experience** Two people are working together on a Microsoft Word document. User A authored the document and stored it in the OneDrive for Business personal storage site, which is located in France. User B is in Canada and asks Microsoft 365 Copilot to rewrite a paragraph in the document. The paragraph User B submitted as the prompt, as well as the rewrite options Microsoft 365 Copilot provides \(the "content of interactions" in this case\) are stored in Canada; the original document remains in France, as does any rewrite the user accepts into that document.

**Teams Meeting Experience** Microsoft Teams meeting recording video location is determined by the user *PDL* that starts the recording, or when meetings have an automatic recording policy, the location is determined by the meeting organizer. When users in other regions interact with Microsoft 365 Copilot in Teams, those user prompts and corresponding responses are stored in the location of the user that asks the Microsoft 365 Copilot questions.

### Migration and User Experience

When a user interacts with Microsoft 365 Copilot \(using apps such as Word, PowerPoint, Excel, OneNote, Loop, or Whiteboard\), we store data about these interactions. The stored data includes the user's prompt and Copilot's response, including citations to any information used to ground Copilot's response. We refer to the user's prompt and Copilot's response to that prompt as the "content of interactions" and the record of those interactions is the user's Copilot interaction history. For example, this stored data provides users with Copilot interaction history in [Microsoft 365 Copilot Chat](https://support.microsoft.com/topic/get-started-with-copilot-for-microsoft-365-5b00a52d-7296-48ee-b938-b95b7209f737) and [meetings in Microsoft Teams](https://support.microsoft.com/office/get-started-with-copilot-in-microsoft-teams-meetings-0bf9dd3c-96f7-44e2-8bb8-790bedf066b1). This data is processed and stored in alignment with contractual commitments with your organization's other content in Microsoft 365, such as [Advanced Data Residency](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-adr-overview?view=o365-worldwide).

Customers who select [Advanced Data Residency](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-adr-overview?view=o365-worldwide) are subject to [ADR migration](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-adr-initiate-migration?view=o365-worldwide). For details about the customer experience during migration, see [Data Residency for Microsoft Teams](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-service-teams?view=o365-worldwide#user-experience).

### How can I determine customer data location?

You can find the actual data location in Microsoft 365 admin center. In the coming months, you will be able to find the actual data location for committed data, by navigating to **Settings > Org settings > Organization profile > Data location**.
