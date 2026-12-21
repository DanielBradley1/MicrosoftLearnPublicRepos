<!-- Source: https://learn.microsoft.com/en-us/microsoft-365/commerce/plan-subscription-model-reference?view=o365-worldwide -->
<!-- Sitemap-Last-Modified: 2026-12-15 -->

# Microsoft 365 services, plans, programs, licenses, and subscriptions

This article explains how Microsoft 365 services, plans, purchasing programs, licenses, subscriptions, and tenants relate to one another. It is a reference for billing administrators and other people who need to understand what their organization buys, who may use it, and how it is paid for.

Not every purchase provides a license for each user. Depending on the product, an organization may buy user licenses, device licenses, additional capacity, or funding for measured usage. These models may work together: a user license might include storage, while additional capacity or eligible usage creates separate charges. Licensing defines the right to use a product; the charging model determines what the organization pays for.

Important

**Who manages what:** Microsoft defines its services, plans, licensing programs, and license terms. Your organization manages its subscriptions and tenant within those terms. The seller and agreement determine how purchases and billing are handled. Administrators with the required permissions configure services, assign applicable user or device licenses, and manage capacity or usage-based billing where supported.

## Ownership overview

The following table summarizes each element in the Microsoft 365 hierarchy, who owns it, and what it represents.

| Concept | Owned by | What it is |
| --- | --- | --- |
| **Service** | Microsoft | A specific cloud-based workload or capability delivered by Microsoft \(for example, Exchange Online, Microsoft Teams, Microsoft Purview Insider Risk Management\). |
| **Plan** | Microsoft | A predefined, non-customizable bundle of one or more services that Microsoft makes available for purchase \(for example, Microsoft 365 E3 or Microsoft 365 Business Premium\). |
| **Program** | Microsoft | Rules for acquiring eligible products through a licensing arrangement, such as Enterprise Agreement or Cloud Solution Provider. A program, purchasing channel, and customer agreement aren't interchangeable. |
| **License** | Microsoft \(granted to your organization\) | The right to use a product under its terms. A license may cover a user or device; other offers provide capacity or fund measured usage rather than a pool of user licenses. |
| **Subscription** | Your organization | A purchase or trial of a product or plan for a defined period under the applicable agreement. Depending on the offer, it supplies user or device licenses, capacity, or another service entitlement. |
| **Tenant** | Your organization | The Microsoft Entra instance that contains your organization's user accounts, groups, and the cloud services your subscriptions entitle you to. |

Note

**Diagram coming soon:** Reference architecture

## Services

A **Microsoft 365 Service** is a specific cloud-based application or capability that Microsoft defines, operates, and delivers as part of the Microsoft 365 portfolio. Examples include:

- **Exchange Online** — cloud-hosted email and calendar
- **SharePoint Online** — intranet, document storage, and collaboration
- **Microsoft Teams** — meetings, chat, and calling
- **Microsoft Defender for Office 365** — email and collaboration threat protection
- **Microsoft Purview Insider Risk Management** — insider threat detection and investigation
- **Microsoft Intune** — endpoint management and mobile device management

Microsoft maintains a formal service description for each service that specifies its features, feature availability across plans, data residency, compliance commitments, and service-level agreements. For more information about each Microsoft 365 service description see [Microsoft 365 and Office 365 service descriptions](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-service-descriptions-technet-library).

## Plans

A **Microsoft 365 Plan** is a predefined bundle of one or more Microsoft 365 services that Microsoft makes available for purchase. Microsoft determines which services are included in each plan — plans aren't customizable. Your organization selects the plan \(or combination of plans\) that most closely matches the services you need.

Plans are organized into five plan families based on organization type and size.

### Microsoft 365 for business

Designed for organizations with up to 300 users. Business plans include productivity apps, email, Teams, and varying levels of security and device management.

| Plan | Best for |
| --- | --- |
| **Microsoft 365 Apps for Business** | Organizations that need the latest Office desktop apps and OneDrive storage but don't require email hosting or Teams. |
| **Microsoft 365 Business Basic** | Organizations that primarily work in the browser and need hosted email, Teams, and web versions of Office apps. |
| **Microsoft 365 Business Standard** | Organizations that need the full desktop Office apps plus email, Teams, and collaboration tools. |
| **Microsoft 365 Business Premium** | Organizations that need everything in Business Standard plus advanced security, device management, and information protection. |

For plan details and pricing, see [Microsoft 365 for business plans](https://www.microsoft.com/microsoft-365/business/compare-all-microsoft-365-business-products).

### Microsoft 365 for enterprise

Designed for organizations with more than 300 users, or any size organization that requires advanced compliance, security, or analytics capabilities.

| Plan | Best for |
| --- | --- |
| **Microsoft 365 E3** | Core productivity, security, and compliance capabilities for enterprise organizations. |
| **Microsoft 365 E5** | Advanced security \(Defender Suite\), compliance \(Purview Suite\), and analytics. Includes all E3 capabilities plus advanced threat protection, voice calling, and Power BI Pro. |
| **Microsoft 365 F3** | Frontline and field workers who need purpose-built tools on shared or mobile devices. |

Microsoft 365 E3 customers can also purchase add-ons such as the Microsoft Defender Suite or the Microsoft Purview Suite to enhance specific capabilities. For plan details and pricing, see [Microsoft 365 for enterprise plans](https://www.microsoft.com/microsoft-365/enterprise/microsoft-365-plans-and-pricing#plans).

### Microsoft 365 Frontline

Frontline plans are designed for workers who are rarely at a desk—retail associates, healthcare workers, manufacturing floor staff, and similar roles.

| Plan | Description |
| --- | --- |
| **Microsoft 365 F1** | Teams \(no calling or meetings\), SharePoint, OneDrive, and basic identity and security features. |
| **Microsoft 365 F3** | Includes everything in F1 plus Microsoft 365 Apps, Exchange email, and advanced device management. |

### Microsoft 365 Education

Plans for educational institutions include tools built for teaching and learning, student and faculty licensing, and education-specific compliance features. See [Microsoft 365 Education](https://www.microsoft.com/education/products/microsoft-365) for available plans.

### Microsoft 365 Government

Plans are available for US federal, state, local, and tribal government agencies. These plans meet US government compliance requirements including FedRAMP High, DoD IL2–IL5, and ITAR.

Microsoft provides three primary Microsoft 365 government cloud environments:

| Environment | Description | Typical customers |
| --- | --- | --- |
| **GCC \(Government Community Cloud\)** | A dedicated environment with U.S. data residency and government-aligned compliance | Federal civilian agencies, state and local governments, contractors |
| **GCC High** | A more isolated environment designed for elevated compliance and sovereignty requirements | U.S. Defense agencies and contractors handling controlled Unclassified Information \(CUI\) |
| **DoD** | A highly restricted environment dedicated to the U.S. Department of Defense | DoD agencies and mission partners |

Each environment represents a different point along the sovereignty and isolation spectrum.

#### When to use each U.S. government cloud environment

##### Use GCC when:

- You require U.S.-only data residency
- You don't handle ITAR, DFARS-regulated CUI, or DoD mission data
- Your compliance requirements align with FedRAMP Moderate-level controls

##### Use GCC High when:

- You handle Controlled Unclassified Information \(CUI\)
- Your contracts require FedRAMP High, DFARS, or ITAR/EAR compliance
- You require stronger isolation from commercial cloud infrastructure

##### Use DoD when:

- You're part of, or directly support, the U.S. Department of Defense
- Your workloads must meet DoD SRG Impact Level 5 requirements
- You require the highest degree of operational isolation

These distinctions reflect architectural decisions made as Microsoft evolved our sovereign cloud offerings.

See [Microsoft 365 Government](https://www.microsoft.com/microsoft-365/government) for more details about available plans.

#### How Microsoft 365 differs across U.S. government cloud environments

Microsoft 365 workloads are broadly consistent across environments, but differences exist due to isolation and compliance requirements:

- Feature availability may differ
- Release timing typically lags behind commercial environments
- Third-party integrations are more restricted in higher-isolation environments

These differences are an expected outcome of the architectural evolution that led to sovereign cloud environments, not a limitation of individual products.

For more information, see [Feature availability](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-platform-service-description/microsoft-365-copilot#feature-availability).

## Programs

A **licensing program** defines how eligible organizations acquire Microsoft products. To understand a purchase relationship, distinguish the channel, agreement, and billing arrangement:

| Concept | What it explains | Examples |
| --- | --- | --- |
| Purchasing channel | Who handles the purchase. | Microsoft online, a Microsoft account team, a Cloud Solution Provider \(CSP\) partner, or a licensing reseller. |
| Agreement or program terms | The commercial rules for eligible products and purchases. | Microsoft Customer Agreement \(MCA\), Microsoft Online Subscription Agreement \(MOSA\), Enterprise Agreement \(EA\), or Microsoft Products and Services Agreement \(MPSA\). |
| Billing arrangement | Who invoices the customer and where payment settings are managed. | A Microsoft billing account and profile, a partner's invoice, or the applicable licensing agreement's financial administration. |

These concepts overlap. **MCA doesn't mean Web Direct only**: it supports eligible direct, Microsoft sales-led, and CSP relationships. **Partner** doesn't identify one agreement: a partner might sell through CSP or help administer a licensing agreement. A CSP customer's MCA is separate from the Microsoft Partner Agreement \(MPA\) used by the partner.

### Common purchase relationships

| Purchase relationship | Agreement and billing context |
| --- | --- |
| Direct Microsoft online purchase | Microsoft handles the purchase and applicable billing. Identify whether the purchase uses MCA or an existing MOSA account; their payment settings and procedures differ. MOSA is an older direct-purchase agreement, not a new channel to select. |
| Microsoft sales-led purchase | A Microsoft account team arranges the eligible offer and agreement. MCA for Enterprise \(MCA-E\) uses MCA administration, not the classic volume licensing pages. A sales-led EA follows its own agreement procedures. |
| CSP partner purchase | The customer accepts the required MCA and reseller relationship. The partner handles the customer's orders, invoices, and contracted support. Tenant administrative access is a separate approval. |
| Licensing-agreement purchase | EA/EAS, Open Value, MPSA, and other eligible programs have their own rules. Classic volume licensing records are in the Microsoft 365 admin center; MPSA uses Microsoft Business Center. VLSC retired in April 2024. |
| Eligible prepaid or reseller product-key purchase | The customer redeems a key for the specified business product and term. Redemption differs from online checkout and isn't the same procedure for every kind of key. |

An organization may use several purchase relationships in the same tenant. Identify the route for **each purchase**, rather than assuming the whole tenant is an MCA, partner, or volume licensing customer. The agreement name alone doesn't determine product availability, commitment length, cancellation rights, or service configuration.

Education, nonprofit, government, and regional offerings have additional eligibility and availability requirements. For example, Microsoft 365 operated by 21Vianet has its own operator-provided subscription and billing arrangements. Third-party marketplace apps also follow their offer's purchasing and publisher terms.

Not every plan is offered through every channel or program. Check [Microsoft 365 product offerings](https://www.microsoft.com/licensing/terms/productoffering/Microsoft365/all) for the applicable program instead of assuming that an offer sold through one route is available through another.

## Licenses

A **license** is the right to use a product under its license terms. Many Microsoft 365 plans license each user, but that isn't the only model. Some products license a device; other offers provide service capacity or charge for measured usage. Those purchases don't necessarily create licenses to assign to individual user accounts.

The product determines what must be licensed, how access is enabled, and what quantity is purchased or measured.

| Model | What it covers or measures | How it works |
| --- | --- | --- |
| Per-user licensing | A named person's right to use the included services. | A subscription supplies user licenses. Administrators assign them to accounts, directly or through supported groups or automation. Microsoft 365 E3 is an example. |
| Device-based licensing | The right to use the licensed product on a supported device. | An eligible device offer licenses the device rather than each person using that product on it. Microsoft 365 Apps for enterprise \(device\) is an example; it doesn't also grant those users separate Exchange or Teams entitlements. |
| Capacity | An included or purchased amount of storage or other service capacity. | Capacity applies at the scope defined by the product, such as a tenant or environment. Extra SharePoint storage adds capacity; it doesn't add user licenses. |
| Usage-based billing | Actual consumption, measured in the service's units. | Supported billing and access settings enable eligible usage. Charges may draw on prepaid credits or pay-as-you-go funding. Copilot Credits are an example of a consumption unit, not a count of licensed users. |

These aren't interchangeable options for every product. Availability depends on the offer, agreement, country or region, and cloud environment. Device licensing isn't available with every Microsoft 365 plan. It also differs from **shared computer activation**, which still requires each user to have a qualifying license.

Capacity and usage-based billing describe how service amounts are supplied or charged; they don't remove licensing requirements. A service may require a qualifying user license as well as capacity or usage funding. Buying credits doesn't replace that prerequisite, and unused user licenses don't automatically become credits.

For user-based subscriptions, the purchased quantity supplies the pool of licenses. An administrator assigns the required licenses before users access services that require those assignments. The service being available in the tenant doesn't prove that each user is licensed or has permission to use every resource.

Key points about licenses:

- **Unassigned user licenses**: Purchased licenses that haven't been assigned remain available in the pool. Charges follow the purchased quantity and commitment, not simply the assigned count. Removing an assignment doesn't reduce the purchase.
- **Tenant-level services**: A feature may operate across the tenant while still requiring licenses for the users it covers or benefits. Its licensing terms determine those requirements; a visible setting or enabled policy doesn't establish that everyone is licensed. Other services have separate capacity or usage requirements.
- **Admin accounts and licenses**: Dedicated admin accounts used only for administrative tasks don't typically need a full productivity license. For example, a SharePoint administrator account doesn't need a Microsoft 365 E3 license to manage SharePoint settings in the admin center. As a security best practice, use separate, role-specific admin accounts that aren't assigned broad productivity licenses.

The [Microsoft Product Terms](https://www.microsoft.com/licensing/terms) define applicable use rights.

### Services vs. licenses

A common point of confusion is the relationship between a service and a license. They're distinct:

- A **service** is the workload itself — the technology capability running in Microsoft's cloud that users interact with.
- A **license** is the right to use a product under its terms. The right isn't always assigned to a user account.

One user or device license may cover several services. A single service may also have different licensing and charging options for different offers. For example, a user license may include service access and a storage allowance, while extra storage is purchased separately.

Purchasing, assignment, and service configuration are separate. A per-user service may be provisioned but unavailable to a user who lacks the required assignment. A licensed device must meet its product's configuration requirements. A capacity or usage-based service needs the applicable allocation, billing connection, and access settings where required. None of these actions automatically grants permission to every site, file, or other resource.

## Subscriptions

A **subscription** is a purchase or trial of a product or plan for a defined period. The governing agreement sets its commercial terms; the subscription records the product, purchased quantity, and term. Your organization manages changes through the supported customer or seller process. That quantity might represent user licenses, device licenses, or capacity rather than a number of people.

A Microsoft 365 subscription is associated with its product or add-on, purchasing arrangement, and customer tenant. An active subscription makes the purchased entitlement available under the offer's terms. Administrators must still complete the applicable assignment, capacity allocation, or service configuration.

Usage-based billing may supplement a subscription rather than replace it. A **Microsoft 365 product subscription** supplies the purchased product entitlement; an **Azure subscription** may provide the billing and resource scope for supported metered services. They aren't the same thing and may be stacked.

Important subscription concepts:

- **Multiple subscriptions**: A single organization \(tenant\) can hold multiple subscriptions simultaneously. For example, most employees might use a Microsoft 365 E3 subscription while the security team uses a Microsoft 365 E5 subscription for its advanced security services.
- **Subscription ≠ license**: The subscription records the purchase and its commitment. The license defines the right to use the product. For per-user products, purchased licenses must be assigned through a supported method; device, capacity, and usage-based offers follow their own requirements.
- **Trial subscriptions**: Microsoft offers trial subscriptions for most plans. Trial subscriptions expire after a set period, after which the associated services become unavailable. You can convert a trial subscription to a paid subscription before it expires.

## Tenant and user accounts

Your **Microsoft 365 tenant** is the foundational container for your organization's Microsoft 365 presence. It holds:

- Your organization's user accounts and security groups
- The services provisioned by your active subscriptions
- Your security and compliance policies
- Your DNS domain names \(for example, contoso.com\)

A tenant may be created during initial Microsoft 365 sign-up. If your organization already has the intended tenant, purchase or activate additional subscriptions for that tenant. A later purchase doesn't automatically attach to the correct tenant merely because it belongs to the same organization.

**User accounts** identify people and hold the licenses assigned to them for user-based products. For a service that requires a per-user license:

1. The organization must have the required product entitlement in the user's tenant.
2. The required license must be assigned to the user's account, directly or through a supported assignment method.

Those conditions don't replace service permissions or access policies. Device-based, capacity, and usage-based services follow their own licensing and access rules; they don't all require a separate user-license assignment.

## Summary

The following table captures the full Microsoft 365 hierarchy in one view.

| Level | What it is | Owned by | Example |
| --- | --- | --- | --- |
| **Service** | A cloud workload or capability | Microsoft | Exchange Online, Teams, Purview Insider Risk Management |
| **Plan** | A predefined bundle of services for purchase | Microsoft | Microsoft 365 E3, Microsoft 365 Business Premium |
| **Program** | Rules for acquiring eligible products through a licensing arrangement | Microsoft | Enterprise Agreement, CSP |
| **License** | The right to use a product under its terms; not limited to user accounts | Microsoft \(granted to your organization\) | Microsoft 365 E3 user license or Microsoft 365 Apps device license |
| **Subscription** | A purchase or trial of a product or plan under the applicable agreement | Your organization | An E3 user subscription or an extra-storage subscription |
| **Tenant** | The container for identities and provisioned services | Your organization | contoso.onmicrosoft.com |

User and device licensing explain who or what is licensed. Capacity and usage models explain how service amounts are provided or charged. A single tenant may use several of these models together.

## Related content

- [Microsoft 365 and Office 365 service descriptions](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-service-descriptions-technet-library) — authoritative reference for each service's features and plan availability
- [Microsoft 365 product offerings and program availability](https://www.microsoft.com/licensing/terms/productoffering/Microsoft365/all) — full list of plans and which programs offer them
- [Microsoft licensing programs](https://www.microsoft.com/en-us/Licensing/licensing-programs/licensing-programs) — guidance for selecting the right licensing program
