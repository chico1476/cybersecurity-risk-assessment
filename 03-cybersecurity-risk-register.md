# Cybersecurity Risk Register

## Assessment Overview

This risk register identifies and prioritizes simulated cybersecurity risks affecting RioValley Financial Services using a methodology informed by NIST SP 800-30 Rev. 1.

## Risk Scoring Methodology

Risk Score = Likelihood x Impact

### Likelihood

| Score | Description |
|---|---|
| 1 | Rare |
| 2 | Unlikely |
| 3 | Possible |
| 4 | Likely |
| 5 | Almost Certain |

### Impact

| Score | Description |
|---|---|
| 1 | Negligible |
| 2 | Minor |
| 3 | Moderate |
| 4 | Major |
| 5 | Severe |

### Risk Classification

| Score | Risk Rating |
|---|---|
| 1-4 | Low |
| 5-11 | Moderate |
| 12-19 | High |
| 20-25 | Critical |

## Risk Register

| Risk ID | Asset ID | Threat | Assumed Vulnerability | Likelihood | Impact | Score | Rating | Recommended Mitigation |
|---|---|---|---|---|---|---|---|---|
| R-001 | AST-002 | Account compromise | Incomplete MFA enforcement | 5 | 5 | 25 | Critical | Enforce MFA and conditional access |
| R-002 | AST-001 | Data breach | Excessive database permissions | 4 | 5 | 20 | Critical | Implement RBAC and access reviews |
| R-003 | AST-008 | Ransomware | Unpatched endpoints | 4 | 5 | 20 | Critical | Implement patch management and EDR |
| R-004 | AST-009 | Phishing | Insufficient email security and awareness | 5 | 4 | 20 | Critical | Strengthen email filtering and employee training |
| R-005 | AST-004 | Cloud data exposure | Misconfigured cloud resources | 4 | 5 | 20 | Critical | Review configurations and monitor cloud security |
| R-006 | AST-005 | Data loss | Untested backups | 3 | 5 | 15 | High | Implement isolated backups and recovery testing |
| R-007 | AST-011 | Third-party compromise | Inadequate vendor assessments | 3 | 5 | 15 | High | Establish vendor security assessments |
| R-008 | AST-003 | Privilege abuse | Excessive administrative access | 4 | 4 | 16 | High | Enforce least privilege and privileged access reviews |
| R-009 | AST-006 | Unauthorized network access | Overly permissive firewall rules | 3 | 4 | 12 | High | Review firewall rules and network segmentation |
| R-010 | AST-012 | Mobile device compromise | Missing device security policies | 3 | 3 | 9 | Moderate | Implement mobile device management and encryption |

## Risk Assessment Summary

- Critical risks: 5
- High risks: 4
- Moderate risks: 1
- Low risks: 0
- Total identified risks: 10

## Prioritization

Critical risks should receive immediate management attention, followed by high and moderate risks.

Risk treatment decisions should also consider business dependencies, existing controls, regulatory obligations, available resources, and organizational risk tolerance.

## Limitations

All vulnerabilities, likelihood scores, and impact scores are hypothetical assessment assumptions. No actual vulnerabilities have been discovered or validated against production systems.

Current risk levels will be evaluated during the security control assessment. Residual risks will be estimated after proposed mitigations are considered.
