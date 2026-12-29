<!-- Source: https://learn.microsoft.com/en-us/defender-for-identity/ops-guide/ops-guide-weekly -->
<!-- Sitemap-Last-Modified: 2026-08-08 -->

# Weekly operational guide - Identity security in Microsoft Defender

Review recommended identity security activities in Microsoft Defender for your team on a weekly basis. These tasks include reviewing Secure Score recommendations, responding to emerging threats with custom detections, and proactively hunting for threats. Performing these checks each week helps security administrators and SOC analysts identify identity-related risks early and maintain a strong security posture.

## Review Secure score recommendations

**Where**: In Microsoft Defender, select **Secure score**.

**Persona**: Security and compliance administrators, SOC analysts

Microsoft Secure Score shows security recommendations that matter most to your organization. For Defender for Identity, these recommendations focus on monitoring on-premises identities and weak points in your identity infrastructure.

To view Secure Score recommendations per product, in Microsoft Defender, select **Secure score > Recommended actions**, and group the list by **Product**.

For more information, see:

- [Microsoft Defender for Identity's security posture assessments](https://learn.microsoft.com/en-us/defender-for-identity/security-assessment)
- [Microsoft Secure Score](https://learn.microsoft.com/en-us/microsoft-365/security/defender/microsoft-secure-score)

## Review and respond to emerging threats

**Where**: In Microsoft Defender, select **Hunting > Advanced hunting**

**Persona**: Security and compliance administrators, SOC analysts

Configure custom detections in Microsoft Defender to monitor and respond to events like suspected breach activity and misconfigured endpoints.

Custom detection rules use advanced hunting queries. They can trigger alerts and response actions on their own. Run these rules regularly to stay on top of new alerts and take action.

For more information, see:

- [Custom detections overview](https://learn.microsoft.com/en-us/microsoft-365/security/defender/custom-detections-overview)
- [Create and manage custom detections rules](https://learn.microsoft.com/en-us/microsoft-365/security/defender/custom-detection-rules)

## Proactively hunt

**Where**: In Microsoft Defender, select **Hunting > Advanced hunting**.

**Persona**: SOC analysts

You might want to proactively hunt on a daily or weekly basis, depending on your level as a SOC analyst.

Use Microsoft Defender advanced hunting to proactively explore through the last 30 days of raw data, including Defender for Identity data correlated with data streaming from other Microsoft Defender services.

Inspect events in your network to locate threat indicators and entities, including both known and potential threats.

We recommend that beginners use guided advanced hunting, which provides a query builder. If you're comfortable using Kusto Query Language \(KQL\), build queries from scratch as needed for your investigations.

For more information, see [Proactively hunt for threats with advanced hunting in Microsoft Defender](https://learn.microsoft.com/en-us/microsoft-365/security/defender/advanced-hunting-overview).

## Related content

- [Microsoft Defender Security operations overview](https://learn.microsoft.com/en-us/security/operations/overview)
- [Identity security operational guide](https://learn.microsoft.com/en-us/defender-for-identity/ops-guide/ops-guide)
- [Daily operational guide - Identity security in Microsoft Defender](https://learn.microsoft.com/en-us/defender-for-identity/ops-guide/ops-guide-daily)
- [Monthly operational guide - Identity security in Microsoft Defender](https://learn.microsoft.com/en-us/defender-for-identity/ops-guide/ops-guide-monthly)
- [Quarterly or ad-hoc operational guide - Identity security in Microsoft Defender](https://learn.microsoft.com/en-us/defender-for-identity/ops-guide/ops-guide-quarterly)
