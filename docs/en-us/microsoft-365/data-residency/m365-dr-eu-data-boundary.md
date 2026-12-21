<!-- Source: https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-eu-data-boundary?view=o365-worldwide -->
<!-- Sitemap-Last-Modified: 2026-12-19 -->

# EU Data Boundary for Microsoft 365

The *EU Data Boundary* is a geographically defined boundary within which Microsoft stores and processes [*Customer Data*](https://www.microsoft.com/licensing/terms/product/Glossary/all) and personal data for enterprise online services, including Microsoft 365.

Note

This article summarizes how the *EU Data Boundary* applies to Microsoft 365. The official *EU Data Boundary* documentation should always take precedence for the comprehensive commitments available and can be found at [What is the EU Data Boundary?](https://learn.microsoft.com/en-us/privacy/eudb/eu-data-boundary-learn).

## Overview

The *EU Data Boundary* commitment covers *Customer Data*, pseudonymized personal data in system-generated logs, and Professional Services [*Data at Rest*](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-key-terms-definitions?view=o365-worldwide#table-12-key-terms-and-definitions) for services identified in the [Microsoft Product Terms](https://www.microsoft.com/licensing/terms/product/PrivacyandSecurityTerms/MPSA).

These commitments are subject to limited circumstances where data might be transferred outside the *EU Data Boundary*. For details on those transfers, see [EU Data Boundary transfers for all services](https://learn.microsoft.com/en-us/privacy/eudb/eu-data-boundary-transfers-for-all-services).

Important

The *EU Data Boundary* documentation reflects the current state as of its date of publication. Microsoft continues to deploy more services and service capabilities within the *EU Data Boundary* and updates the documentation accordingly.

## Countries or regions and datacenter locations

The *EU Data Boundary* consists of countries or regions in the [*European Union \(EU\)*](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-key-terms-definitions?view=o365-worldwide#table-12-key-terms-and-definitions) and the [*European Free Trade Association \(EFTA\)*](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-key-terms-definitions?view=o365-worldwide#table-12-key-terms-and-definitions):

- **Countries or regions in the EU**: Austria, Belgium, Bulgaria, Croatia, Cyprus, Czechia, Denmark, Estonia, Finland, France, Germany, Greece, Hungary, Ireland, Italy, Latvia, Lithuania, Luxembourg, Malta, Netherlands, Poland, Portugal, Romania, Slovakia, Slovenia, Spain, and Sweden.
- **Countries or regions in EFTA**: Iceland, Liechtenstein, Norway, and Switzerland.

Microsoft uses or might use datacenters announced or currently operating in Austria, Belgium, Denmark, Finland, France, Germany, Greece, Ireland, Italy, Netherlands, Norway, Poland, Spain, Sweden, and Switzerland.

## Configure Microsoft 365 for the EU Data Boundary

Microsoft 365 customers with a sign-up location in a country or region in the *EU* or *EFTA* are in scope for the *EU Data Boundary*. However, customers who purchased [Multi-Geo Capabilities](https://learn.microsoft.com/en-us/microsoft-365/data-residency/microsoft-365-multi-geo?view=o365-worldwide) aren't in scope for the *EU Data Boundary*, even if their [*Tenant*](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-key-terms-definitions?view=o365-worldwide#table-12-key-terms-and-definitions) is listed as being in a country or region in the *EU* or *EFTA*.

You can check your *Tenant's* country or region in the [Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/change-address-contact-and-more).

**Microsoft 365 Copilot Cowork**

For Microsoft 365 *Tenants* in scope for the *EU Data Boundary*, inference for Cowork prompts and responses runs within the boundary when Cowork uses models hosted by Microsoft, OpenAI or Anthropic. If the *Tenant* allows [flex routing](https://learn.microsoft.com/en-us/copilot/manage/copilot-flex-routing), inference may run outside the boundary during periods of peak demand.

## Data types in scope

The *EU Data Boundary* covers the following data categories:

- **Customer Data** — All data, including text, sound, video, image files, and software, provided to Microsoft by or on behalf of a customer through use of the online service. *Customer Data* doesn't include Professional Services Data or information used to configure resources.
- **Personal data in system-generated logs** — Logs created as part of regular service operation that might contain fields identifying specific persons. All personal data in system-generated logs is pseudonymized using encryption, masking, tokenization, or data blurring.
- **Professional Services Data** — All data provided to Microsoft by or on behalf of a customer through an engagement with Microsoft to obtain Professional Services.

## Relationship to other data residency offerings

The *EU Data Boundary* is one of several [*Data Residency*](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-key-terms-definitions?view=o365-worldwide#table-12-key-terms-and-definitions) options available for Microsoft 365. For a comparison of all offerings, see [Compare data residency offerings](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-compare-offerings?view=o365-worldwide).

Other *Data Residency* solutions include:

- [Product Terms Data Residency](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-product-terms?view=o365-worldwide) — Commitments included at no additional cost for eligible tenants.
- [Advanced Data Residency](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-adr-overview?view=o365-worldwide) — A paid add-on providing expanded *Data Residency* commitments for additional workloads.
- [Multi-Geo Capabilities](https://learn.microsoft.com/en-us/microsoft-365/data-residency/microsoft-365-multi-geo?view=o365-worldwide) — Allows organizations to span their storage across multiple geographies.

## Related content

- [What is the EU Data Boundary?](https://learn.microsoft.com/en-us/privacy/eudb/eu-data-boundary-learn)
- [EU Data Boundary locations](https://learn.microsoft.com/en-us/privacy/eudb/eu-data-boundary-learn#eu-data-boundary-countries-and-datacenter-locations)
- [How to configure services for use in the EU Data Boundary](https://learn.microsoft.com/en-us/privacy/eudb/eu-data-boundary-learn#how-to-configure-services-for-use-in-the-eu-data-boundary)
- [EU Data Boundary transfers for all services](https://learn.microsoft.com/en-us/privacy/eudb/eu-data-boundary-transfers-for-all-services)
- [What is Microsoft 365 Data Residency?](https://learn.microsoft.com/en-us/microsoft-365/data-residency/m365-dr-what-is-data-residency?view=o365-worldwide)
- [Microsoft Trust Center — EU Data Boundary](https://www.microsoft.com/trust-center/privacy/european-data-boundary-eudb)
