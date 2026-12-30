# Security Control Assessment

## Purpose

This assessment evaluates simulated security controls within RioValley Financial Services, identifies control gaps, and maps recommended improvements to NIST CSF 2.0.

## Control Assessment Criteria

- Effective: The control is implemented and operates as intended.
- Partially Effective: The control is implemented but has identified weaknesses.
- Ineffective: The control does not adequately address the identified risk.
- Not Implemented: The required control is absent.
- Not Assessed: Insufficient evidence exists to determine effectiveness.

## Security Control Assessment

| Control ID | Risk ID | Security Control | NIST CSF 2.0 | Simulated Current State | Simulated Effectiveness | Recommended Action |
|---|---|---|---|---|---|---|
| CTL-001 | R-001 | Multi-Factor Authentication | PR.AA-03 | MFA enabled for administrators only | Partially Effective | Expand MFA to all applicable accounts |
| CTL-002 | R-002 | Role-Based Access Control | PR.AA-05 | Excessive database permissions | Ineffective | Conduct access reviews and enforce RBAC |
| CTL-003 | R-003 | Patch Management | PR.PS-02 | Inconsistent endpoint patching | Partially Effective | Establish automated patch management |
| CTL-004 | R-004 | Security Awareness Training | PR.AT-01 | No formal training program | Not Implemented | Establish recurring security awareness training |
| CTL-005 | R-005 | Cloud Configuration Management | PR.PS-01 | Inconsistent configuration reviews | Partially Effective | Establish secure configuration baselines |
| CTL-006 | R-006 | Backup and Recovery | PR.DS-11 | Backups exist but recovery is untested | Partially Effective | Perform documented recovery tests |
| CTL-007 | R-007 | Third-Party Risk Management | GV.SC-07 | No formal vendor assessment process | Not Implemented | Establish vendor risk assessment procedures |
| CTL-008 | R-008 | Privileged Access Management | PR.AA-05 | Excessive administrator privileges | Ineffective | Enforce least privilege and periodic access reviews |
| CTL-009 | R-009 | Network Access Protection | PR.IR-01 | Overly permissive firewall rules | Partially Effective | Review firewall rules and implement segmentation |
| CTL-010 | R-010 | Mobile Device Security | PR.PS-01 | No standardized mobile configuration | Not Implemented | Establish mobile device management policies |

## Audit Evidence Requirements

| Control ID | Evidence Required | Validation Method |
|---|---|---|
| CTL-001 | MFA configuration and authentication logs | Review configurations and test authentication |
| CTL-002 | User permissions and access review records | Compare access against approved job roles |
| CTL-003 | Patch compliance reports | Verify installation of required security updates |
| CTL-004 | Training records and completion reports | Verify employee training participation |
| CTL-005 | Cloud configuration reports | Compare configurations against approved baselines |
| CTL-006 | Backup logs and restoration test results | Observe or review documented restoration testing |
| CTL-007 | Vendor assessments and security agreements | Review vendor control evidence and risk findings |
| CTL-008 | Privileged account inventory | Verify administrative permissions and approvals |
| CTL-009 | Firewall configurations and network diagrams | Review authorized traffic and segmentation rules |
| CTL-010 | Device compliance and encryption reports | Verify enforcement of mobile device policies |

## Assessment Summary

- Effective: 0
- Partially Effective: 5
- Ineffective: 2
- Not Implemented: 3
- Total Controls Assessed: 10

## Recommendations

Prioritize authentication, access management, endpoint protection, security awareness, and cloud configuration improvements.

Assign control owners, establish remediation deadlines, and validate corrective actions before closing identified gaps.

## Assessment Limitations

All control conditions and effectiveness ratings are hypothetical. The evidence listed represents documentation that would be requested during an actual assessment. No production security controls have been tested, and no audit opinion or compliance certification is being issued.

## Reference

National Institute of Standards and Technology. (2024). The NIST Cybersecurity Framework (CSF) 2.0. https://doi.org/10.6028/NIST.CSWP.29
