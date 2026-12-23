<!-- Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-knowledge-setup-scripts -->
<!-- Sitemap-Last-Modified: 2026-10-12 -->

# Set up ServiceNow Knowledge connector prerequisites by using background scripts

You can run background scripts that automate some configuration steps for the [ServiceNow Knowledge Microsoft 365 Copilot connector](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-knowledge-overview). These scripts perform the same configuration as the corresponding manual steps described in [Set up the ServiceNow service](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-knowledge-admin-setup), [Grant table access](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/granting-table-access-servicenow-knowledge), and [Federated Auth](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-knowledge-deployment#federated-auth-federated-identity-credentials). They don't introduce any extra permissions, plugins, or external connections.

The scripts are hosted in the [ServiceNow Knowledge connector setup scripts GitHub repo](https://github.com/microsoft/copilot-servicenow-connector-setup-scripts).

Start with the [setup checklist](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-knowledge-admin-setup#setup-checklist) to identify which scripts apply to your authentication method and user criteria flow. The step numbers in this article match the checklist. Run only the scripts that apply to your flow.

## Prerequisites

The scripts require the following prerequisites:

- ServiceNow admin account with the `security_admin` role elevated.
- Access to **System Definition** > **Scripts - Background** in your ServiceNow instance.

For each script, edit only its **CONFIGURATION** section, select **Run script**, and review the output summary before continuing.

## Scripts overview

The following table lists and describes the scripts.

| Script | What it does | Equivalent manual steps |
| --- | --- | --- |
| [federated\_auth\_setup.js](https://github.com/microsoft/copilot-servicenow-connector-setup-scripts/blob/main/federated_auth_setup.js) | Configures Federated Auth \(OIDC\): the provider configuration, Application Registry entity, `useraccount` auth scope, and machine integration user. For Federated Auth deployments only. | [Federated Auth](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-knowledge-deployment#federated-auth-federated-identity-credentials) |
| [row\_level\_acl\_setup.js](https://github.com/microsoft/copilot-servicenow-connector-setup-scripts/blob/main/row_level_acl_setup.js) | Creates service account, custom role, and row-level READ ACLs for all required tables | [Create service account and set up permissions](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-knowledge-admin-setup#create-service-account-and-set-up-permissions-to-index-items) and [Grant table access](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/granting-table-access-servicenow-knowledge) |
| [field\_level\_acl\_setup.js](https://github.com/microsoft/copilot-servicenow-connector-setup-scripts/blob/main/field_level_acl_setup.js) | Creates field-level READ ACLs \(`table.*`\) for tables where field values are restricted | [Grant field-level access](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/granting-table-access-servicenow-knowledge#grant-field-level-access) |
| [scripted\_rest\_api\_setup.js](https://github.com/microsoft/copilot-servicenow-connector-setup-scripts/blob/main/scripted_rest_api_setup.js) | Creates the Scripted REST API endpoint for the Advanced connector flow | [Set up REST API](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-knowledge-admin-setup#set-up-rest-api) |
| [incremental\_identity\_sync\_setup.js](https://github.com/microsoft/copilot-servicenow-connector-setup-scripts/blob/main/incremental_identity_sync_setup.js) | Adds the `user_changes` resource for incremental identity sync, grants read access to the audit tables, and enables table auditing. For Advanced flow only. | [Set up REST API for incremental identity sync](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-knowledge-admin-setup#set-up-rest-api-for-incremental-identity-sync) |

All scripts are:

- **Idempotent** — Safe to run multiple times. The scripts reuse existing records and don't create duplicates.
- **Non-destructive** — The scripts don't modify, delete, or overwrite any existing records.
- **Self-contained** — No external dependencies or network calls outside your ServiceNow instance.

## Step 1: Set up federated authentication

If you deploy the connector by using the **Federated Auth \(Federated Identity Credentials\)** authentication option, run the `federated_auth_setup.js` script first. It configures the OpenID Connect \(OIDC\) provider, the Application Registry entity, the `useraccount` auth scope, and the machine integration user that the connector authenticates as. For other authentication methods, such as Basic auth or OAuth 2.0, skip this section.

1. Elevate your role to `security_admin` in ServiceNow.
2. Go to **All** > **System Definition** > **Scripts - Background**.
3. Copy the script from [federated\_auth\_setup.js](https://github.com/microsoft/copilot-servicenow-connector-setup-scripts/blob/main/federated_auth_setup.js) and paste it into the script editor.

   Tip

   Set the `SP_OBJECT_ID` \(service principal object ID\) and `TENANT_ID` \(Microsoft Entra tenant ID\) variables in the **CONFIGURATION** section before you run the script. To find these values, see [Federated Auth](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-knowledge-deployment#federated-auth-federated-identity-credentials).
4. Select **Run script**.
5. Review the output summary to confirm all steps completed successfully.

Next, [verify the OIDC configuration and integration user](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-knowledge-deployment#verification). Skip the manual creation steps. After verification, use the same service principal object ID as `USER_ID` in step 2.

## Step 2: Grant row-level access

The `row_level_acl_setup.js` script creates a service account user, a custom role, assigns the role to the user, and creates row-level READ ACLs for all tables required by the connector.

1. Elevate your role to `security_admin` in ServiceNow.
2. Go to **All** > **System Definition** > **Scripts - Background**.
3. Copy the script from [row\_level\_acl\_setup.js](https://github.com/microsoft/copilot-servicenow-connector-setup-scripts/blob/main/row_level_acl_setup.js) and paste it into the script editor.

   Tip

   In the **CONFIGURATION** section, enter the required `USER_ID`. The script has no default for this value. Use the ID for your authentication method: the first-party service principal object ID for Federated Auth, your registered app's service principal object ID for Entra OIDC, or your service account's User ID for Basic or OAuth. Keep the same crawl role name in subsequent scripts.
4. Select **Run script**.
5. Review the output summary to confirm all steps completed successfully.

**What the script doesn't do:**

- It doesn't grant field-level access. If the service account can view rows but field values aren't visible, you need to grant field-level access separately. See [Grant field-level access](#grant-field-level-access-if-needed).
- It doesn't set the service account password. If your authentication method requires a password, set it manually.

### Verify row-level access

For Federated Auth or Microsoft Entra ID OpenID Connect, first check that the integration user identified by the service principal object ID has the crawl role and that the target table's read ACLs grant access to that role. These checks confirm the configuration, not that the user can read the data.

To verify access for any authentication method, query the target table as the ServiceNow user the connector authenticates as. For Basic authentication, first set a strong, unique password that meets your organization's password policy, and use the service account's credentials in a REST client. For example, the following request reads one knowledge article:

```http
GET https://<instance>.service-now.com/api/now/table/kb_knowledge?sysparm_limit=1
```

Confirm that the response returns a row. Check that the row includes the expected field values. This request verifies access only to the table you queried. During [connector setup](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-knowledge-deployment#roll-out), **Preview data** provides an additional check of article fields, not a substitute for reading the target table.

Note

On Zurich and later releases, the script marks the service account as a machine identity \(`identity_type = machine`\), which automatically enables "Web service access only". Machine identity accounts can't be impersonated through the ServiceNow UI. Don't use impersonation for these checks.

If a query returns rows but expected field values are missing, [check field-level access](#grant-field-level-access-if-needed) on that table.

Once you confirm the expected rows and fields are readable, follow the next step for your flow:

- **Simple:** Skip the Advanced API setup and [complete the predeployment checks](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-knowledge-admin-setup#before-you-create-the-connection).
- **Advanced:** [Create the user criteria API \(step 3\)](#set-up-rest-api-for-advanced-flow).

### Grant field-level access \(if needed\)

Run this step **only** if the service account can view rows but field values appear empty. The `field_level_acl_setup.js` script creates a field-level READ ACL \(`table.*`\) for each table you list and links it to the custom role used for row-level access.

Warning

On a table that has no existing field-level read ACL, creating a `table.*` read ACL **removes field read access for every user that doesn't have the connector role**. ServiceNow has no default `*.*` read ACL to fall through to, so the new `table.*` ACL becomes the only match. To limit the impact, the script ships with an **empty `TABLES` list** and with `DRY_RUN` set to `true`, so the first run makes **no changes** and only reports what it would do. Review that output, add only the tables you verified actually restrict field values, and prefer per-field ACLs for shared, platform-wide tables \(such as `sys_user`, `sys_user_group`, `sys_dictionary`, `sys_properties`, and `core_company`\). For details, see [Grant field-level access](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/granting-table-access-servicenow-knowledge#grant-field-level-access).

1. [Query each candidate table as the connector user](#verify-row-level-access). Include a table only if you confirm that the connector user can read its rows but not the affected fields.
2. Elevate your role to `security_admin` in ServiceNow.
3. Go to **All** > **System Definition** > **Scripts - Background**.
4. Copy the script from [field\_level\_acl\_setup.js](https://github.com/microsoft/copilot-servicenow-connector-setup-scripts/blob/main/field_level_acl_setup.js) and paste it into the script editor.
5. Add the tables you confirmed in step 1 to the `TABLES` list at the top of the script. If your role name differs from the default \(`copilot_connector`\), also update the `TARGET_ROLE_NAME` variable.
6. Leave `DRY_RUN` set to `true` and select **Run script**. The script makes no changes. It lists the ACLs it would create and flags each table where it would add the first field-level read ACL \(which would remove field read access for users without the connector role\).
7. Review the dry-run output and remove any table you don't intend to restrict.
8. Set `DRY_RUN` to `false` and select **Run script** again to create the ACLs.

**How to verify:**

1. As the connector user, repeat the [table query](#verify-row-level-access) that showed the missing values. Confirm that the same rows now include the expected field values.
2. Check the side effect on other users. Sign in as \(or impersonate\) an affected non-admin user who doesn't have the connector role, and confirm they still have the field access they need. Don't use the service account for this check. It holds the connector role, so it keeps access and would report success even if other users are locked out. Admins also bypass the restriction when **Admin overrides** is set.

After verifying field access, return to the [next step for your flow](#verify-row-level-access).

## Step 3: Create the user criteria API \(Advanced only\)

If your ServiceNow instance uses advanced scripts in user criteria \(rather than simple user or group-based criteria\), select the **Advanced** flow when you configure the connector in the Microsoft 365 admin center. Run the `scripted_rest_api_setup.js` script to create the `GetAllUserCriteriaV2` resource that the connector calls to resolve user criteria at query time.

To determine whether your instance uses advanced user criteria, see [Check for advanced scripts and hierarchical permissions](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-knowledge-admin-setup#check-for-advanced-scripts-and-hierarchical-permissions-in-servicenow).

1. Elevate your role to `security_admin` in ServiceNow.
2. Go to **All** > **System Definition** > **Scripts - Background**.
3. Copy the script from [scripted\_rest\_api\_setup.js](https://github.com/microsoft/copilot-servicenow-connector-setup-scripts/blob/main/scripted_rest_api_setup.js) and paste it into the script editor.

   Tip

   By default, the scripts use the `copilot_connector` role for the crawling service account. If your service account uses a different custom role, update the `ROLE_NAME` variable at the top of the script before you run it. For example: `var ROLE_NAME = 'copilot_connector';`.
4. Choose **Run script** and review the output summary.

**How to verify:**

1. Go to **Scripted REST APIs** > **Microsoft Copilot**. Under **Security**, confirm **Default ACLs** shows **Microsoft Copilot, Scripted REST External Default**.
2. Open the **GetAllUserCriteriaV2** resource. Under **Security**, confirm **Requires authentication** and **Requires ACL authorization** are checked, and **ACLs** shows **Microsoft Copilot, Scripted REST External Default**.
3. Confirm the resource uses the `POST` method and `/user_criteria_v2` relative path. Record the API namespace for the Microsoft 365 admin to enter in step 5.

For the complete resource configuration and script, see [Set up REST API](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-knowledge-admin-setup#set-up-rest-api).

If you want incremental identity sync, [configure it next](#set-up-incremental-identity-sync). Otherwise, [complete the predeployment checks](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-knowledge-admin-setup#before-you-create-the-connection).

## Step 4: Add incremental identity sync \(Advanced, optional\)

Incremental identity sync keeps identity changes—new or removed users, role and group memberships, and user criteria definitions—up to date between full crawls. This step is optional and applies only to the **Advanced** flow. Run the `incremental_identity_sync_setup.js` script after you create the **Microsoft Copilot** scripted REST API \(by script or manually\).

1. Elevate your role to `security_admin` in ServiceNow.
2. Go to **All** > **System Definition** > **Scripts - Background**.
3. Copy the script from [incremental\_identity\_sync\_setup.js](https://github.com/microsoft/copilot-servicenow-connector-setup-scripts/blob/main/incremental_identity_sync_setup.js) and paste it into the script editor.

   Tip

   By default, the script uses the `copilot_connector` role for the crawling service account. If your service account uses a different custom role, update the `ROLE_NAME` variable at the top of the script before you run it.
4. Choose **Run script** and review the output summary.

**What the script does:**

- Adds the `user_changes` resource \(`GET` `/user_changes`\) to the **Microsoft Copilot** scripted REST API.
- Creates row-level READ ACLs for `sys_audit` and `sys_audit_delete`, linked to the crawling role.
- Enables **table-level** auditing on `sys_user`, `sys_user_has_role`, `sys_user_grmember`, and `user_criteria`, and sets the field-level audit flags on the monitored fields. Table-level auditing is what lets ServiceNow record field changes in `sys_audit` \(and deletions in `sys_audit_delete`\).

**How to verify:**

1. Go to **Scripted REST APIs** > **Microsoft Copilot** and open the **user\_changes** resource. Confirm it uses the `GET` method and `/user_changes` relative path, with **Requires authentication** and **Requires ACL authorization** checked.
2. Make a test change and a test deletion to an audited record, then confirm entries appear in `sys_audit` and `sys_audit_delete`.

For the complete resource configuration, script, and auditing requirements, see [Set up REST API for incremental identity sync](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-knowledge-admin-setup#set-up-rest-api-for-incremental-identity-sync).

Next, [complete the predeployment checks](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-knowledge-admin-setup#before-you-create-the-connection).

## Configuration options

Each script includes a clearly marked **CONFIGURATION** section at the top where you can customize:

- **Role name** — Default: `copilot_connector`
- **Service account user ID \(`USER_ID`\)** — Required for `row_level_acl_setup.js`; no default value. For Basic or OAuth 2.0, enter the User ID of the ServiceNow account that the connector uses to crawl \(for example, `microsoft.copilot`\). For Federated Auth or Microsoft Entra ID OpenID Connect, use the service principal object ID for your [authentication method](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-knowledge-admin-setup#setup-checklist).
- **Table lists** — Add or remove tables based on your instance requirements

## Verify service account permissions

For Basic or OAuth authentication, use the **Copilot Connector Checker Tool** to confirm that all required permissions are configured correctly:

1. Open the [Copilot Connector Checker Tool](https://testconnectivity.microsoft.com/tests/CopilotServiceNowGraphConnectors/input).
2. Choose the authentication type in the **Authentication Type** field: Basic or OAuth \(recommended\).
3. Complete the fields and choose **Perform Test**.
4. The tool automatically validates connectivity, verifies credentials, checks table-level permissions, provides a summary of results, and recommends next steps as needed.

## Related content

- [Set up the ServiceNow service for connector ingestion](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-knowledge-admin-setup)
- [Grant table access to a service account in ServiceNow](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/granting-table-access-servicenow-knowledge)
- [Deploy the ServiceNow Knowledge connector](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/servicenow-knowledge-deployment)
- [Setup scripts GitHub repo](https://github.com/microsoft/copilot-servicenow-connector-setup-scripts)
