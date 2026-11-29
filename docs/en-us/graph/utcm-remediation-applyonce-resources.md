<!-- Source: https://learn.microsoft.com/en-us/graph/utcm-remediation-applyonce-resources -->
<!-- Sitemap-Last-Modified: 2026-11-17 -->

# Supported resources for remediation and applyOnce \(preview\)

Tenant Configuration Management \(TCM\) drift remediation and `applyOnce` monitors change workload configuration on behalf of the signed-in administrator. These capabilities are available in preview through Microsoft Graph beta. TCM is available only in the global service, not in national clouds.

## Resource support

The following resources are currently supported in the preview.

Grant the delegated workload permissions to the TCM service principal. Assign the listed administrative role to the signed-in user, not to the service principal.

### Microsoft Copilot resources

The delegated permission in this table belongs to Microsoft Graph.

Important

The 20 Copilot resources are Office Cloud Policy Service \(OCPS\) settings. TCM supports these settings only in tenant-level policies in the Microsoft 365 Apps admin center. Before using TCM, ensure that the target setting isn't configured in any group-level policy in that admin center. If it is, monitoring, snapshots, remediation, and `applyOnce` fail for that resource. This restriction doesn't apply to Agent resources.

| Resource | Delegated permission on the TCM service principal | Least-privileged signed-in user role |
| :--- | :--- | :--- |
| [microsoft.copilot.allowconnectedofficeexperiences](https://learn.microsoft.com/en-us/graph/utcm-copilot-resources#allowconnectedofficeexperiences-resource-type) | `CopilotPolicySettings.ReadWrite` | AI Administrator |
| [microsoft.copilot.allowfeedback](https://learn.microsoft.com/en-us/graph/utcm-copilot-resources#allowfeedback-resource-type) | `CopilotPolicySettings.ReadWrite` | AI Administrator |
| [microsoft.copilot.allowfileupload](https://learn.microsoft.com/en-us/graph/utcm-copilot-resources#allowfileupload-resource-type) | `CopilotPolicySettings.ReadWrite` | AI Administrator |
| [microsoft.copilot.allowinadmincenters](https://learn.microsoft.com/en-us/graph/utcm-copilot-resources#allowinadmincenters-resource-type) | `CopilotPolicySettings.ReadWrite` | AI Administrator |
| [microsoft.copilot.allowlogsinfeedback](https://learn.microsoft.com/en-us/graph/utcm-copilot-resources#allowlogsinfeedback-resource-type) | `CopilotPolicySettings.ReadWrite` | AI Administrator |
| [microsoft.copilot.allowofficeexperiencesanalyzingcontent](https://learn.microsoft.com/en-us/graph/utcm-copilot-resources#allowofficeexperiencesanalyzingcontent-resource-type) | `CopilotPolicySettings.ReadWrite` | AI Administrator |
| [microsoft.copilot.allowoptionalconnectedexperiences](https://learn.microsoft.com/en-us/graph/utcm-copilot-resources#allowoptionalconnectedexperiences-resource-type) | `CopilotPolicySettings.ReadWrite` | AI Administrator |
| [microsoft.copilot.allowwebsearch](https://learn.microsoft.com/en-us/graph/utcm-copilot-resources#allowwebsearch-resource-type) | `CopilotPolicySettings.ReadWrite` | AI Administrator |
| [microsoft.copilot.blockaccesstocamerasharing](https://learn.microsoft.com/en-us/graph/utcm-copilot-resources#blockaccesstocamerasharing-resource-type) | `CopilotPolicySettings.ReadWrite` | AI Administrator |
| [microsoft.copilot.blockaccesstoopenfiles](https://learn.microsoft.com/en-us/graph/utcm-copilot-resources#blockaccesstoopenfiles-resource-type) | `CopilotPolicySettings.ReadWrite` | AI Administrator |
| [microsoft.copilot.blockaccesstoscreensharing](https://learn.microsoft.com/en-us/graph/utcm-copilot-resources#blockaccesstoscreensharing-resource-type) | `CopilotPolicySettings.ReadWrite` | AI Administrator |
| [microsoft.copilot.copilotchatpinning](https://learn.microsoft.com/en-us/graph/utcm-copilot-resources#copilotchatpinning-resource-type) | `CopilotPolicySettings.ReadWrite` | AI Administrator |
| [microsoft.copilot.copilotchatsidepane](https://learn.microsoft.com/en-us/graph/utcm-copilot-resources#copilotchatsidepane-resource-type) | `CopilotPolicySettings.ReadWrite` | AI Administrator |
| [microsoft.copilot.copilotpagesnotebooks](https://learn.microsoft.com/en-us/graph/utcm-copilot-resources#copilotpagesnotebooks-resource-type) | `CopilotPolicySettings.ReadWrite` | AI Administrator |
| [microsoft.copilot.frontier](https://learn.microsoft.com/en-us/graph/utcm-copilot-resources#frontier-resource-type) | `CopilotPolicySettings.ReadWrite` | AI Administrator |
| [microsoft.copilot.harmfulcontentprotections](https://learn.microsoft.com/en-us/graph/utcm-copilot-resources#harmfulcontentprotections-resource-type) | `CopilotPolicySettings.ReadWrite` | AI Administrator |
| [microsoft.copilot.imagegeneration](https://learn.microsoft.com/en-us/graph/utcm-copilot-resources#imagegeneration-resource-type) | `CopilotPolicySettings.ReadWrite` | AI Administrator |
| [microsoft.copilot.multipleaccountaccess](https://learn.microsoft.com/en-us/graph/utcm-copilot-resources#multipleaccountaccess-resource-type) | `CopilotPolicySettings.ReadWrite` | AI Administrator |
| [microsoft.copilot.powerpointdesigner](https://learn.microsoft.com/en-us/graph/utcm-copilot-resources#powerpointdesigner-resource-type) | `CopilotPolicySettings.ReadWrite` | AI Administrator |
| [microsoft.copilot.videogeneration](https://learn.microsoft.com/en-us/graph/utcm-copilot-resources#videogeneration-resource-type) | `CopilotPolicySettings.ReadWrite` | AI Administrator |

The `microsoft.copilot.videogeneration` setting is deprecated and no longer applies. See its [resource description](https://learn.microsoft.com/en-us/graph/utcm-copilot-resources#videogeneration-resource-type).

### Microsoft Agent resources

The delegated permission in this table belongs to Microsoft Graph.

| Resource | Delegated permission on the TCM service principal | Least-privileged signed-in user role |
| :--- | :--- | :--- |
| [microsoft.agent.allowedagenttypes](https://learn.microsoft.com/en-us/graph/utcm-agent-resources#allowedagenttypes-resource-type) | `CopilotPolicySettings.ReadWrite` | AI Administrator |
| [microsoft.agent.sharing](https://learn.microsoft.com/en-us/graph/utcm-agent-resources#sharing-resource-type) | `CopilotPolicySettings.ReadWrite` | AI Administrator |
| [microsoft.agent.useraccess](https://learn.microsoft.com/en-us/graph/utcm-agent-resources#useraccess-resource-type) | `CopilotPolicySettings.ReadWrite` | AI Administrator |

### Microsoft Exchange resources

The delegated permission in this table belongs to Exchange Online, not Microsoft Graph. `Exchange.Manage` doesn't replace the `Exchange.ManageAsApp` application permission used for monitoring and snapshots.

| Resource | Delegated permission on the TCM service principal | Signed-in user's role |
| :--- | :--- | :--- |
| [microsoft.exchange.accepteddomain](https://learn.microsoft.com/en-us/graph/utcm-exchange-resources#accepteddomain-resource-type) | `Exchange.Manage` | Exchange Administrator |
| [microsoft.exchange.antiphishpolicy](https://learn.microsoft.com/en-us/graph/utcm-exchange-resources#antiphishpolicy-resource-type) | `Exchange.Manage` | Exchange Administrator OR Security Administrator OR Global Administrator |
| [microsoft.exchange.casmailboxplan](https://learn.microsoft.com/en-us/graph/utcm-exchange-resources#casmailboxplan-resource-type) | `Exchange.Manage` | Exchange Administrator |
| [microsoft.exchange.hostedcontentfilterpolicy](https://learn.microsoft.com/en-us/graph/utcm-exchange-resources#hostedcontentfilterpolicy-resource-type) | `Exchange.Manage` | Security Administrator OR Exchange Administrator |
| [microsoft.exchange.mailboxplan](https://learn.microsoft.com/en-us/graph/utcm-exchange-resources#mailboxplan-resource-type) | `Exchange.Manage` | Exchange Administrator |
| [microsoft.exchange.malwarefilterpolicy](https://learn.microsoft.com/en-us/graph/utcm-exchange-resources#malwarefilterpolicy-resource-type) | `Exchange.Manage` | Security Administrator OR Exchange Administrator OR Global Administrator |
| [microsoft.exchange.organizationconfig](https://learn.microsoft.com/en-us/graph/utcm-exchange-resources#organizationconfig-resource-type) | `Exchange.Manage` | Exchange Administrator |
| [microsoft.exchange.owamailboxpolicy](https://learn.microsoft.com/en-us/graph/utcm-exchange-resources#owamailboxpolicy-resource-type) | `Exchange.Manage` | Exchange Administrator |
| [microsoft.exchange.remotedomain](https://learn.microsoft.com/en-us/graph/utcm-exchange-resources#remotedomain-resource-type) | `Exchange.Manage` | Exchange Administrator |
| [microsoft.exchange.safeattachmentpolicy](https://learn.microsoft.com/en-us/graph/utcm-exchange-resources#safeattachmentpolicy-resource-type) | `Exchange.Manage` | Exchange Administrator OR Security Administrator |
| [microsoft.exchange.safelinkspolicy](https://learn.microsoft.com/en-us/graph/utcm-exchange-resources#safelinkspolicy-resource-type) | `Exchange.Manage` | Security Administrator OR Global Administrator |

`OR` indicates alternative roles, not cumulative requirements. For `antiphishpolicy`, `hostedcontentfilterpolicy`, `malwarefilterpolicy`, `safeattachmentpolicy`, and `safelinkspolicy`, the listed alternatives aren't confirmed least-privilege minima.

### Microsoft Entra resources

The delegated permissions in this table belong to Microsoft Graph.

| Resource | Delegated permission on the TCM service principal | Signed-in user's role |
| :--- | :--- | :--- |
| [microsoft.entra.authenticationmethodpolicy](https://learn.microsoft.com/en-us/graph/utcm-entra-resources#authenticationmethodpolicy-resource-type) | `Policy.ReadWrite.AuthenticationMethod` | Authentication Policy Administrator OR Global Administrator |
| [microsoft.entra.authenticationmethodpolicyemail](https://learn.microsoft.com/en-us/graph/utcm-entra-resources#authenticationmethodpolicyemail-resource-type) | `Policy.ReadWrite.AuthenticationMethod`, `Group.Read.All` | Authentication Policy Administrator OR Global Administrator |
| [microsoft.entra.authenticationmethodpolicyfido2](https://learn.microsoft.com/en-us/graph/utcm-entra-resources#authenticationmethodpolicyfido2-resource-type) | `Policy.ReadWrite.AuthenticationMethod`, `Group.Read.All` | Authentication Policy Administrator OR Global Administrator |
| [microsoft.entra.authenticationmethodpolicysms](https://learn.microsoft.com/en-us/graph/utcm-entra-resources#authenticationmethodpolicysms-resource-type) | `Policy.ReadWrite.AuthenticationMethod`, `Group.Read.All` | Authentication Policy Administrator OR Global Administrator |
| [microsoft.entra.authenticationmethodpolicyvoice](https://learn.microsoft.com/en-us/graph/utcm-entra-resources#authenticationmethodpolicyvoice-resource-type) | `Policy.ReadWrite.AuthenticationMethod`, `Group.Read.All` | Authentication Policy Administrator OR Global Administrator |
| [microsoft.entra.authenticationmethodpolicyx509](https://learn.microsoft.com/en-us/graph/utcm-entra-resources#authenticationmethodpolicyx509-resource-type) | `Policy.ReadWrite.AuthenticationMethod`, `Group.Read.All` | Authentication Policy Administrator OR Global Administrator |
| [microsoft.entra.authorizationpolicy](https://learn.microsoft.com/en-us/graph/utcm-entra-resources#authorizationpolicy-resource-type) | `Policy.ReadWrite.Authorization` | Privileged Role Administrator OR Global Administrator |
| [microsoft.entra.conditionalaccesspolicy](https://learn.microsoft.com/en-us/graph/utcm-entra-resources#conditionalaccesspolicy-resource-type) | `Policy.Read.All`, `Policy.ReadWrite.ConditionalAccess`, `Agreement.Read.All`, `Application.Read.All`, `Group.Read.All`, `RoleManagement.Read.Directory`, `User.Read.All`, `CustomSecAttributeDefinition.Read.All` | Conditional Access Administrator OR Security Administrator OR Global Administrator |
| [microsoft.entra.crosstenantaccesspolicyconfigurationdefault](https://learn.microsoft.com/en-us/graph/utcm-entra-resources#crosstenantaccesspolicyconfigurationdefault-resource-type) | `Policy.ReadWrite.CrossTenantAccess`, `User.Read.All`, `Group.Read.All` | Security Administrator OR Global Administrator |
| [microsoft.entra.crosstenantaccesspolicyconfigurationpartner](https://learn.microsoft.com/en-us/graph/utcm-entra-resources#crosstenantaccesspolicyconfigurationpartner-resource-type) | `Policy.ReadWrite.CrossTenantAccess`; see [additional lookup permissions](#cross-tenant-access-partner-policy-lookup-permissions). | Security Administrator OR Global Administrator |
| [microsoft.entra.externalidentitypolicy](https://learn.microsoft.com/en-us/graph/utcm-entra-resources#externalidentitypolicy-resource-type) | `Policy.ReadWrite.ExternalIdentities` | Global Administrator |
| [microsoft.entra.namedlocationpolicy](https://learn.microsoft.com/en-us/graph/utcm-entra-resources#namedlocationpolicy-resource-type) | `Policy.Read.All`, `Policy.ReadWrite.ConditionalAccess` | Conditional Access Administrator OR Security Administrator OR Global Administrator |
| [microsoft.entra.roledefinition](https://learn.microsoft.com/en-us/graph/utcm-entra-resources#roledefinition-resource-type) | `RoleManagement.ReadWrite.Directory` | Privileged Role Administrator OR Global Administrator |
| [microsoft.entra.securitydefaults](https://learn.microsoft.com/en-us/graph/utcm-entra-resources#securitydefaults-resource-type) | `Policy.ReadWrite.SecurityDefaults` | Security Administrator OR Global Administrator |
| [microsoft.entra.tenantdetails](https://learn.microsoft.com/en-us/graph/utcm-entra-resources#tenantdetails-resource-type) | `Organization.ReadWrite.All` | Billing Administrator OR Global Administrator |

`OR` indicates alternative roles, not cumulative requirements. The listed roles are current setup guidance, not confirmed least-privilege minima. Global Administrator is listed alone for `externalidentitypolicy` while a lower-privileged role is being validated. For `tenantdetails`, role requirements depend on the organization properties being changed; don't generalize this role mapping to unrelated properties.

For `conditionalaccesspolicy`, `authenticationmethodpolicyemail`, `authenticationmethodpolicyx509`, `namedlocationpolicy`, and `crosstenantaccesspolicyconfigurationpartner`, end-to-end validation used Global Administrator. The other listed roles are based on Microsoft Graph documentation and the TCM authorization map and haven't been validated end to end.

For `authenticationmethodpolicyx509`, `Group.Read.All` supports lookup of groups referenced in the baseline.

#### Conditional Access policy restrictions

If a `conditionalaccesspolicy` baseline uses application or service principal filters, the signed-in user also needs the Attribute Definition Reader role. This requirement applies even when the user is a Global Administrator; that role doesn't grant Attribute Definition Reader permissions by default.

#### Cross-tenant access partner policy lookup permissions

For `crosstenantaccesspolicyconfigurationpartner`, grant the following additional delegated permissions to the TCM service principal when the baseline requires the corresponding lookups:

| Baseline lookup | Additional delegated permission |
| :--- | :--- |
| Application | `Application.Read.All` |
| Group | `Group.Read.All` |
| User | `User.Read.All` |

#### Email authentication method policy restrictions

For `authenticationmethodpolicyemail`, only groups and `all_users` are supported as targets. Individual user targets aren't supported.

### Other resources

Support for monitoring and snapshots doesn't imply support for remediation or `applyOnce`. The existing monitoring and snapshot resource documentation remains available:

- [Microsoft Entra resources](https://learn.microsoft.com/en-us/graph/utcm-entra-resources)
- [Exchange resources](https://learn.microsoft.com/en-us/graph/utcm-exchange-resources)
- [Intune resources](https://learn.microsoft.com/en-us/graph/utcm-intune-resources)
- [Security and Compliance resources](https://learn.microsoft.com/en-us/graph/utcm-securityandcompliance-resources)
- [Teams resources](https://learn.microsoft.com/en-us/graph/utcm-teams-resources)

The linked resource schemas describe monitoring and snapshots. Their application-permission guidance doesn't replace the delegated permissions and user roles in the preceding tables.

## Authorization requirements

For each confirmed target resource, the TCM service principal needs delegated workload permissions, including the permissions to read the resource's current state. The signed-in user must have the workload administrative role required to manage that resource.

These requirements are separate from the calling app's `ConfigurationMonitoring.ReadWrite.All` delegated permission. See [Set up permissions for remediation and applyOnce \(preview\)](https://learn.microsoft.com/en-us/graph/utcm-authentication-setup#set-up-permissions-for-remediation-and-applyonce-preview) for the three-principal model and tenant-wide delegated-grant setup.
