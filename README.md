# Microsoft Entra ID Security & Identity Detection Lab

![Focus](https://img.shields.io/badge/Focus-Identity_Security-0078D4?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Partial_Implementation-D97706?style=for-the-badge)

## Overview

A Microsoft Entra ID lab focused on reducing identity attack surface and establishing authentication telemetry for Microsoft Sentinel. This repository documents implemented identity controls and an initial failed-login detection; it is not a completed end-to-end SOAR deployment.

## Documented work

| Area | Evidence |
| --- | --- |
| Tenant configuration, MFA and logging | [Entra ID configuration](01-Attack-Surface/Entra-ID-Configuration.md) |
| Conditional Access, legacy authentication blocking and risk-based policies | [Conditional Access](01-Attack-Surface/Conditional-Access.md) |
| Security groups and role separation | [Identity governance](Entra-ID/identity-governance.md) |
| Initial Sentinel failed-login analytics | [Repeated failed logins](Microsoft-Sentinel/analytics-rules/repeated-failed-logins.md) |

Conditional Access documentation includes report-only testing and subsequent enforcement. Some tenant configuration evidence remains incomplete. The failed-login rule is documented with screenshots; standalone KQL and repeatable validation tests are not yet committed.

## Scope and status

- Documented: identity configuration, Conditional Access, MFA, security groups and initial failed-login analytics.
- Planned / not validated in this repository: password spray and impossible-travel simulations, storage anomaly detections, Defender incident investigations, MITRE mapping and Logic Apps response playbooks.
- Empty scaffold files are retained for future work and are not evidence of implementation.

## Related projects

- [Sentinel Threat Detection Pipeline](https://github.com/hknapp518/sentinel-threat-detection-pipeline) — active threat intelligence and detection engineering project (currently private).
- [Microsoft Purview Governance Lab](https://github.com/hknapp518/Microsoft-Purview-Governance-Lab) — dedicated data security and DLP portfolio; earlier Purview notes remain here for historical context.
- [Azure Healthcare Security Landing Zone](https://github.com/hknapp518/Azure-Healthcare-Security-Landing-Zone) — cloud governance and security architecture.

## Next steps

Export the failed-login KQL, validate positive and negative test cases, and document incident evidence before expanding identity detection coverage.
