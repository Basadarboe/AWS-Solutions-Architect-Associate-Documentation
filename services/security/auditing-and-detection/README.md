# AWS auditing and threat detection

**Recorded status: CloudTrail, Config and Security Hub hands-on; GuardDuty scenario considered**

## Services covered

- **AWS CloudTrail** records supported AWS account/API activity and provides an audit trail.
- **AWS Config** records resource configuration changes and can evaluate resources against rules.
- **AWS Security Hub** aggregates and prioritises security findings from supported AWS services and standards.
- **Amazon GuardDuty** provides threat detection using supported AWS data sources and detection intelligence.

## Dissertation context

These services formed part of the test environment for my completed dissertation, *Evaluating Security Controls and Threat Mitigation Effectiveness in AWS Cloud Environment*.

The documented environment included:

- CloudTrail for activity monitoring.
- AWS Config for configuration monitoring.
- Security Hub for reviewing security findings.
- An over-permissive IAM test user.
- A privilege-escalation test scenario.
- A brute-force login scenario.

GuardDuty was considered as a possible detection scenario. The available record does not establish that a GuardDuty deployment or completed detection test was carried out, so this repository does not claim that it was.

## What this demonstrates

The project connected identity and access-control weaknesses with monitoring and audit services. It provided an opportunity to consider how misconfigurations and suspicious activity can be surfaced for investigation.

## Further practice

- Enable GuardDuty in a dedicated test account/Region and review sample findings.
- Build AWS Config rules for selected security requirements.
- Compare CloudTrail management events, data events and CloudTrail Lake.
- Review Security Hub standards, finding aggregation and remediation workflows.
