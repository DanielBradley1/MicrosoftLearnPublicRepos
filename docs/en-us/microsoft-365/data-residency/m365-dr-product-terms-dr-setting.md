<!-- Source: https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-product-terms-dr-setting?view=o365-worldwide -->
<!-- Sitemap-Last-Modified: 2026-12-15 -->

# Data Residency Setting for customers in select *Geographies*

For definitions of italicized terms, see [Key terms and definitions](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-key-terms-definitions?view=o365-worldwide).

For certain [eligible](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-product-terms-dr-setting?view=o365-worldwide#eligibility-and-availability) *Tenants*, the Microsoft 365 admin center includes a **Data Residency Setting**. It controls whether specific Microsoft 365 *Customer Data* at rest stays in the *Tenant's* country pursuant to certain *Product Terms* conditions or may be stored within the applicable regional location. To access the setting, go to **Admin** > **Settings** > **Org settings** > **Organization profile** > **Data location** > **Commitments**.

***Commercial Tenants***: The setting is **Store Microsoft 365 customer data in-country**. Turning the setting **Off** serves as the customer's documented instructions authorizing Microsoft to store *Customer Data* at rest outside the in-country location that the *Product Terms* provide, within the applicable regional location.

The setting applies to *Customer Data* at rest for the following *Microsoft 365 Core Services* \(in-scope services\):

- Exchange Online
- SharePoint
- OneDrive
- Microsoft Teams
- Microsoft Copilot and Microsoft Copilot Chat

Note

Beginning December 16, 2026, this setting is available in **new** geographies: ***Commercial Tenants***: The setting expands to eligible *Tenants* in **Canada**, **India**, **Japan**, and **the United Kingdom**, in addition to France, Germany, Norway, Sweden, and Switzerland, where the setting is already available.

For eligible *Commercial Tenants* in Canada, India, Japan, and the United Kingdom, the recorded selection takes effect on March 16, 2027.

## Eligibility and availability

### Who is eligible

**Data Residency Setting** availability depends on three criteria that must all be met by a *Commercial Tenant*:

A\) In-scope *Default Geography*

B\) No applicable *Data Residency* commitments

C\) In-scope services within *Default Geography*

#### A\) In-scope *Default Geographies*

The *Tenant* must have a *Default Geography* in one of the following locations:

- Canada
- France
- Germany
- India
- Japan
- Norway
- Sweden
- Switzerland
- United Kingdom

#### B\) No applicable *Data Residency* commitments

The **Data Residency Setting** is only available to *Tenants* who do not have other existing *Data Residency* commitments that may conflict with the setting. The *Tenant* **must not** have one or more of the following *Durable Commitment on Data Location*:

- Advanced Data Residency \(ADR\)
- Advanced Data Residency for Education \(ADR-E\)
- Multi-Geo Capabilities \(Multi-Geo\)

#### C\) In-scope services within *Default Geography*

This **Data Residency Setting** is only available to *Tenants* that have **all** *Microsoft 365 Core Services* within their *Default Geography*. *Tenants* where one or more *Microsoft 365 Core Services* is already stored in a *Macro Region Geography* or alternate *Geography* are not currently eligible. This means the *Current Geography* must match the *Tenant’s* *Committed Geography*.

To see your *Tenant’s* *Current Geography* & *Committed Geography* please see the [Data Location Card](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-data-location-card?view=o365-worldwide).

## Experience for non-eligible *Tenants*

If the **Data Residency Setting** is shown as "not applicable", then it does not apply to your *Tenant*. The lack of eligibility will not impact any existing *Durable Commitment\(s\) on Data Location* and does not imply any changes will be made to your *Tenant’s* *Data at Rest*.

If the setting isn't applicable, you do not need to take any action. The unavailable state:

- doesn't move your data;
- doesn't initiate a migration;
- doesn't itself change your *Current Geography*;
- doesn't itself change your *Committed Geography*; and
- doesn't override another applicable data residency or placement commitment.

The **Data Residency Setting** isn't a general-purpose migration control. If your organization requires a different *Data Residency* solution, review the available [Microsoft 365 data residency offerings](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-compare-offerings?view=o365-worldwide), or contact Microsoft Support.

## What the **Data Residency Setting** does

For eligible ***Commercial Tenants***, the setting determines whether Microsoft maintains the applicable *Product Terms* in-country *Data at Rest* commitment for the services covered by the setting.

For eligible *Tenants*, the effect of the setting depends on the tenant type. The setting applies to *Customer Data* at rest for the *Microsoft 365 Core services* covered by the setting.

### Table 1.1: Data Residency Setting Outcomes by Tenant Type

| Tenant Type | Setting Configured to: On | Setting Configured to: Off |
| --- | --- | --- |
| Commercial | The applicable *Product Terms* in-country *Data at Rest* commitment is active for the *Microsoft 365 Core Services*. | The applicable *Product Terms* in-country *Data at Rest* commitment isn't active for the *Microsoft 365 Core Services*. Microsoft may move and store applicable *Customer Data* outside the *Tenant's* *Geography* within the applicable macro region published for that *Geography*. |

During the 90-day notice period, your existing data location and applicable *Data Residency* treatment will not change. The Tenant administrator can review or change the setting at any time. The recorded selection takes effect when the notice period ends.

After the selection takes effect, Microsoft may begin moving applicable *Customer Data* according to the selected setting and the placement policy for your *Tenant’s* *Geography*. Data movement doesn't necessarily begin or complete on the effective date. Services may move independently, and migration timing can vary.

This setting doesn't affect any [European Union Data Boundary \(EUDB\)](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-key-terms-definitions?view=o365-worldwide#table-12-key-terms-and-definitions) commitment. If your organization has an EUDB commitment, it remains in place regardless of how this setting is configured.

## Applicable macro region when in-country storage isn’t selected

The applicable *Macro Region Geography* available when in-country storage isn’t selected depends on the *Tenant’s* *Default Geography*.

For France, Germany, Norway, Sweden, and Switzerland, the existing implementation allows eligible *Commercial Tenants* to use regional storage within the *European Union Data Boundary \(EUDB\)*.

For eligible *Tenants* in Canada, India, Japan, and the United Kingdom, Microsoft may move and store applicable *Customer Data* for the *Microsoft 365 Core Services* by the setting in the *Geographies* shown below. Microsoft determines placement based on service capacity, performance, latency, resiliency, and other operational requirements.

### Table 1.2: Applicable Macro Regions

| Tenant’s Default Geography | Applicable Macro Region \(Locations Microsoft may use\) |
| --- | --- |
| France, Germany, Norway, Sweden, Switzerland | *Macro Region Geography 4 – European Union/EFTA* |
| Canada | *Macro Region Geography 1 – Europe* |
| India | *Macro Region Geography 2 – Asia Pacific*, excluding Hong Kong Special Administrative Region |
| Japan | *Macro Region Geography 2 – Asia Pacific*, excluding Hong Kong Special Administrative Region |
| United Kingdom | *Macro Region Geography 1 – Europe* |

Each *Microsoft 365 Core service* may use a subset of the locations shown above. The setting does not allow customers to select a particular destination *Geography*, and the *Microsoft 365 Core Services* covered by the setting may be stored in different *Geographies*. Selecting regional storage does not mean that every *Tenant* or *Microsoft 365 Core Service* will move, or that all services will move at the same time.

Because services can move independently, and migrations can take time, *Current Geography* and *Committed Geography* may temporarily differ. Review the [Data Location Card](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-data-location-card?view=o365-worldwide) in the Microsoft 365 admin center for each service's current location and applicable commitment.

Important

For *Tenants* in Canada and the United Kingdom, storage in Europe does not provide or create *European Union Data Boundary \(EUDB\)* commitments. The *European Union Data Boundary \(EUDB\)* applies to eligible *Tenants* with a *Default Geography* in the *European Union/EFTA*. For Canadian and United Kingdom *Tenants*, these *Geographies* identify locations Microsoft may use for [Applicable Macro Region when in-country storage isn’t selected](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-product-terms-dr-setting?view=o365-worldwide#table-12-applicable-macro-regions).

## Changing your selection

Your *Tenant's* selection isn't permanent. The Tenant administrator can change it at any time but must wait 14 days after a change before making another.

For ***Commercial Tenants***, turning the setting **On** restores the applicable *Product Terms* in-country *Data at Rest* commitment for the services covered by the setting. If applicable *Customer Data* has already moved outside the *Geography*, Microsoft will initiate the applicable return-placement process. When you change this setting, your *Committed Geography* updates to reflect your choice. Because moving in-scope *Customer Data* takes time, your *Data Location Card* might temporarily show a mismatch between your *Current Geography* and *Committed Geography* until the move completes. Completion can take approximately six months or longer.

Note

While your data moves, your *Data Location Card* may temporarily show a mismatch between your *Current Geography* and your *Committed Geography* until the move completes. For more information, see [Data Residency Setting changed](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-data-location-card?view=o365-worldwide#data-residency-setting-changed).
