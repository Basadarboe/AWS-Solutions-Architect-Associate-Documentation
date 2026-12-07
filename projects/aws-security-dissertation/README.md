# Project: Evaluating Security Controls and Threat Mitigation Effectiveness in AWS Cloud Environment

**Recorded status: Dissertation completed; practical test environment described**

## Overview

This project evaluated AWS security controls and threat-mitigation effectiveness in a controlled cloud test environment. It examined identity permissions, audit visibility, configuration monitoring and security findings.

## Services used

| AWS service | Role in the test environment |
|---|---|
| AWS IAM | Identity and permission configuration, including an over-permissive test user |
| AWS CloudTrail | Activity and API-event monitoring |
| AWS Config | Resource configuration monitoring |
| AWS Security Hub | Consolidated security findings and security posture visibility |

## Test scenarios described

- An over-permissive IAM user.
- A privilege-escalation scenario.
- A brute-force login scenario.

GuardDuty was considered as a possible detection scenario, but the available project record does not confirm a completed GuardDuty deployment/test. It is therefore not listed as a service successfully implemented in the project.

## Skills and learning demonstrated

- Understanding the relationship between IAM permissions and cloud security risk.
- Using audit and configuration services to improve visibility.
- Considering how suspicious activity and insecure configurations can be investigated.
- Relating preventive controls to detective controls.

## Scope and evidence

This was an academic learning/test environment, not an enterprise security assessment. Add the dissertation abstract, methodology summary, redacted screenshots and results tables only where they are available and do not expose credentials, account identifiers or sensitive data.
