The following document describes one possible implementation of entitlements at Binghamton University, which could be configured and provisioned within the IAMBing system.  

| Entitlement        | Students | Faculty | Staff   | Applicants | Alumni |
|--------------------|----------|---------|---------|------------|--------|
| Google Account     | x        | x       | x       |            | ?      |
| BU Account         | x        | x       | x       | x          |        |
| Enforce 2FA        | x        | x       | x       |            | ?      |
| Student Wifi       | x        |         |         |            |        |
| Employee Wifi      | Request  | x       | x       |            |        |
| Student VPN        | x        |         |         |            |        |
| Employee VPN       | Request  | x       | x       |            |        |
| Student Bingview   | x        |         |         |            |        |
| Employee Bingview  | Request  | x       | x       |            |        |
| RDP Access         | Request  | Request | Request |            |        |
| Firewall Exception | Request  | Request | Request |            |        |

**Key:**
* An 'x' indicates that the entitlement will be automatically added as soon as the specified individual enters a given population, and the entitlement will be automatically removed as soon as they no longer fall within the specified population.  
* 'Request' indicates that the entitlement may be _manually_ added at the user's request, provided that they follow any relevant policies, and the request is approved.  For more information about manually managing entitlements, visit [Understanding Entitlements](Understanding-Entitlements)