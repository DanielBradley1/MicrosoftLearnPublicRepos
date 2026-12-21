<!-- Source: https://learn.microsoft.com/en-us/microsoft-365/enterprise/m365-dr-service-agent365?view=o365-worldwide -->
<!-- Sitemap-Last-Modified: 2026-12-15 -->

# Agent 365 Observability data residency handling

## Overview

Observability is a feature of Microsoft 365, not only Agent 365. This article explains how Agent 365 Observability \("Agent 365"\) stores agent activity data, determines its storage location, and handles changes in regional availability.

Agent 365 records what happens during an agent action or session so that administrators, security teams, and compliance teams can understand agent activity, performance, and outcomes.

This article focuses on ***Data at Rest***: data retained in storage, rather than where an agent or model runs. Copies sent to other services, including Microsoft Defender, have their own storage and retention behavior.

> If you rely on *Data at Rest* commitments for **Microsoft 365 Copilot**, **Microsoft 365 Copilot Chat**, or **Microsoft 365 Copilot Cowork**, review how the applicable Observability scenario handles copies of that data. In the separately licensed Agent 365 scenario, prompts and responses included in telemetry might be stored in a different *Geography* from the source service. Read [how storage location is determined](#how-storage-location-is-determined) to understand the implications for your *Data Residency* requirements.

For definitions of italicized terms, see [Key terms and definitions](https://learn.microsoft.com/en-us/microsoft-365/enterprise/m365-dr-key-terms-definitions?view=o365-worldwide).

## What data Agent 365 Observability stores

Supported agents send telemetry describing their activity. Depending on the source platform and developer instrumentation, that telemetry can include:

- agent, tenant, user, conversation, and run identifiers;
- model calls and tool activity;
- timing and performance information;
- completion status and errors; and
- session inputs and outputs, including user prompts and responses.

For custom and third-party agents, developers control which telemetry fields are sent through the supported integration. A record can therefore contain customer content as well as operational information.

Telemetry can create an additional stored record of source-service data. For example, a prompt included in a trace becomes part of that record. For Microsoft 365 first-party Observability, the telemetry remains within the hosting service's compliance and *Data Residency* scope; an additional copy does not, by itself, make the data independently governed Agent 365 data. In the separately licensed Agent 365 scenario, the source service's storage location does not, by itself, determine where the additional copy is stored.

Agent 365 observability data contains two main content categories:

- Conversational content: includes user prompts and responses
- Non-conversational content: Metadata \(e.g., UPNs, tool names, errors, etc.\)

The classification depends on what a record contains, not what the record is called. Any trace that contains a user prompt or response is conversational content and within Agent 365's *Data Residency* scope and stored in a supported *Local Region Geography*.

## When collection starts

For supported Microsoft first-party agents, Observability is part of the hosting Microsoft 365 service. Telemetry collection for these agents does not require an Agent 365 or Microsoft 365 E7 license. This does not grant an Agent 365 entitlement or change the compliance and *Data Residency* requirements applicable to the hosting service.

Separately, in the licensed Agent 365 scenario, assigning the first qualifying Agent 365 or Microsoft 365 E7 license can provision Observability for the *Tenant* and start collection and storage for that scenario. License assignment is therefore an activation path, not a prerequisite for all Observability collection.

Not every assignment method displays the license-assignment notice. For example, assignment through PowerShell can activate the service without displaying that notice. Whether a notice is displayed does not waive applicable residency requirements. See [Regional availability](#regional-availability) for the country/region limitations and the different storage behavior of the two paths.

## How storage location is determined

Agent 365 Observability uses the *Tenant's* *Default Geography* and applicable *Local Region Geography* \(when available\) to determine placement. The *Tenant's* *Default Geography* is derived from the country/region supplied when the Microsoft Entra ID *Tenant* is created and cannot be changed after *Tenant* creation.

Note

There are multiple *Geography* terms that each describe different concepts. Refer to the [Key terms and definitions table](https://learn.microsoft.com/en-us/microsoft-365/enterprise/m365-dr-key-terms-definitions?view=o365-worldwide#table-12-key-terms-and-definitions) for more details.

For a licensed Agent 365 scenario, the regional placement model follows this sequence:

1. Determine the *Tenant's* *Geography*.
2. Determine whether Agent 365 Observability supports storage in the applicable *Local Region Geography*.
3. Where *Local Region Geography* is supported, write new applicable Observability content to that *Geography*.
4. Before a supported *Local Region Geography* is available, use the service's current *Macro Region Geography* for licensed *Tenants*.

The license-independent first-party path has separate storage restrictions described under [Regional availability](#regional-availability).

### Regional availability

This table includes all available *Local Region Geographies*, as well as the United States, and applies to **user prompts and returned responses stored at rest**.

| Country/region | A365 *Data Residency* commitment supported |
| --- | --- |
| Australia | Yes |
| Austria | No |
| Brazil | Yes |
| Canada | Yes |
| Chile | No |
| Denmark | No |
| France | Yes |
| Germany | Yes |
| India | Yes |
| Indonesia | No |
| Israel | No |
| Italy | Yes |
| Japan | Yes |
| Malaysia | No |
| Mexico | No |
| New Zealand | Yes |
| Norway | Yes |
| Poland | Yes |
| Qatar | No |
| South Africa | Yes |
| South Korea | Yes |
| Spain | No |
| Sweden | Yes |
| Switzerland | Yes |
| Taiwan | No |
| United Arab Emirates | Yes |
| United Kingdom | Yes |
| United States | Yes |

For countries marked **No**, Agent 365 Observability *Data at Rest* is not currently available in a *Local Region Geography* and there is no ETA for availability.

**Licensed Agent 365 scenario:** *Tenants* with an Agent 365 entitlement in those countries use *Macro Region Geography* placement rather than storage in their *Local Region Geography*. An Agent 365 entitlement supplied through Microsoft 365 E7 counts as licensed.

**License-independent Microsoft 365 first-party path:** Collection without an Agent 365 or Microsoft 365 E7 license does not mean storage is available in every *Geography*. For *Tenants* in countries marked **No** without an Agent 365 entitlement, the planned behavior is not to copy data into Agent 365 Observability while a *Local Region Geography* is unavailable.

Important

These are regional availability and storage limitations, not exceptions to the hosting service's applicable residency commitments. License assignment or display of a notice does not waive those commitments. This availability information is specific to Agent 365 Observability, not to every Microsoft service offered in a country/region.

### Placement for a licensed Tenant

This diagram covers a licensed Agent 365 scenario, not license-independent first-party collection or its no-copy restriction.

![Flowchart showing how a licensed \*Tenant's\* \*Geography\* and \*Local Region Geography\* availability determine Agent 365 Observability storage placement.](https://learn.microsoft.com/en-us/microsoft-365/enterprise/media/data-residency/m365-dr-agent365-placement-for-a-licensed-tenant-1116.png?view=o365-worldwide)

The *Macro Region Geography* path describes placement before *Local Region Geography* availability. It is not a fallback for a capacity shortage in a *Geography* already represented as supported.

## Retention and changes in regional availability

Agent 365 Observability retains observability customer content for 30 days. Data transferred to another service follows that service's retention policy; the Observability retention period does not describe every downstream copy.

The planned transition to newly available *Local Region Geographies* changes where new records are written:

1. New applicable content is written to the *Local Region Geography*.
2. Content already stored in the *Macro Region Geography* remains there for the rest of its 30-day retention lifecycle and is then deleted.
3. Existing content is not copied to the new *Geography* as a separate migration.

During that transition, older and newer Observability records can be stored in different *Geographies*. The change is applied by the service rather than through a separate customer migration request.

![Agent 365 Observability storage transition when a supported \*Local Region Geography\* becomes available. New records are stored in the \*Local Region Geography\*; existing records remain in the \*Macro Region Geography\* until their 30-day retention period ends, then are deleted rather than migrated.](https://learn.microsoft.com/en-us/microsoft-365/enterprise/media/data-residency/m365-dr-agent365-retention-and-changes-in-regional-availability-1116.png?view=o365-worldwide)

## Additional Notes

- Observability also supplies relevant agent activity to Microsoft Defender for security experiences. Transferred traces can include session inputs and outputs. Defender applies its own storage and retention model. For more information, see:

  - [Data handling and privacy in Microsoft Defender as part of Agent 365](https://learn.microsoft.com/en-us/defender-xdr/security-for-ai/privacy-defender-agent-365)
  - [Data retention and data security in Microsoft Defender XDR](https://learn.microsoft.com/en-us/defender-xdr/data-privacy)

- Non-conversational content or certain service-generated data used for metrics calculation and analytics may be replicated and stored in the EU for EU-based *Tenants* and in the United States for *Tenants* in other regions.

## Viewing actual data location

Tenant-admin reporting of actual Agent 365 Observability data location is planned. The reporting interface and availability date have not been confirmed. A location report describes where data is stored, not a separate *Data Residency* commitment.

## Related documentation

- [Microsoft Agent 365 platform overview](https://learn.microsoft.com/en-us/microsoft-agent-365/overview)
- [Microsoft Agent 365 platform service description](https://learn.microsoft.com/en-us/office365/servicedescriptions/microsoft-agent-365/microsoft-agent-365)
- [Agent 365 Observability concepts](https://learn.microsoft.com/en-us/microsoft-agent-365/developer/observability-concepts)
- [Data handling, data residency, and compliance in Agent 365 Observability](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/data-residency-protection-compliance)
