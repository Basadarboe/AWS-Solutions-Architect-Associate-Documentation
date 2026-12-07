# AWS SAA-C03 Learning Tracker

This tracker summarises the documented learning and practical work captured in this repository. The status is intentionally conservative and should be upgraded only when there is evidence of further study or a completed lab.

## Service and topic coverage

| Domain / service | Recorded experience | Status | Documentation |
|---|---|---|---|
| Amazon EC2 | Launched and configured instances, security groups, EBS, SSH/CLI, user data and web-server software | Hands-on | [EC2](services/compute/ec2/README.md) |
| Amazon VPC | Configured VPC networking, CIDR addressing, subnets and network access controls; troubleshot EC2–RDS connectivity | Hands-on | [VPC](services/networking/vpc/README.md) |
| Amazon Route 53 | Studied hosted zones, records, routing policies, health checks, failover, TTL and private DNS resolution | Studied / revised | [Route 53](services/networking/route-53/README.md) |
| Amazon S3 | Created buckets; used encryption, versioning, Block Public Access and lifecycle settings; integrated S3 with WordPress | Hands-on | [S3](services/storage/s3/README.md) |
| EBS and EFS | Studied storage characteristics and use cases; EBS volumes used in EC2 learning | Mixed: hands-on EBS / studied EFS | [EBS and EFS](services/storage/ebs-efs/README.md) |
| RDS and Aurora | Deployed MySQL RDS, configured Multi-AZ and a read replica, and explored Aurora | Hands-on | [RDS and Aurora](services/databases/rds-aurora/README.md) |
| DynamoDB | Studied NoSQL concepts and GSI versus LSI behaviour in exam practice | Studied / revised | [DynamoDB](services/databases/dynamodb/README.md) |
| Redshift, ElastiCache and EMR | Covered service purpose and use cases in SAA learning | Studied / revised | [Analytics and caching](services/databases/analytics-and-caching/README.md) |
| IAM | Worked with users, roles and policies; investigated least privilege and over-permissive access | Hands-on | [IAM](services/security/iam/README.md) |
| CloudTrail, Config and Security Hub | Used in the dissertation test environment | Hands-on | [Auditing and detection](services/security/auditing-and-detection/README.md) |
| GuardDuty | Considered as a detection scenario in dissertation planning; no completed deployment is confirmed in the record | Needs further validation | [Auditing and detection](services/security/auditing-and-detection/README.md) |
| CloudWatch | Created a billing alarm and studied monitoring use cases | Hands-on | [CloudWatch](services/monitoring/cloudwatch/README.md) |
| CloudFront | Configured a distribution for WordPress media stored in S3 | Hands-on | [CloudFront](services/content-delivery/cloudfront/README.md) |
| Lambda and API Gateway | Studied serverless execution, concurrency and API caching concepts | Studied / revised | [Serverless and messaging](services/application-integration/serverless-and-messaging/README.md) |
| SQS, SNS, Kinesis, Step Functions, SWF, Fargate | Covered service roles and scenario-based use cases; practical deployment is not confirmed | Studied / revised | [Serverless and messaging](services/application-integration/serverless-and-messaging/README.md) |
| High availability and scaling | Built a learning architecture using ALB, Auto Scaling and multiple Availability Zones | Hands-on | [High availability](architecture/high-availability-and-scaling/README.md) |
| Resilience and disaster recovery | Studied failover, redundancy, active-active/active-passive and recovery concepts | Studied / revised | [Resilience](architecture/resilience-and-disaster-recovery/README.md) |

## Known practical work

### Fault-tolerant WordPress architecture

A learning environment combining EC2, an internet-facing Application Load Balancer, an Auto Scaling Group, RDS, S3 and CloudFront. The intended Auto Scaling Group capacity was two instances across three Availability Zones. An initial health-check configuration caused unexpected scaling activity; the configuration was corrected and the intended two-instance arrangement was reached.

### AWS security dissertation

**Title:** *Evaluating Security Controls and Threat Mitigation Effectiveness in AWS Cloud Environment.*

The test environment used CloudTrail, AWS Config and Security Hub. Test scenarios included an over-permissive IAM user, a privilege-escalation scenario and a brute-force login scenario. GuardDuty was considered as a possible detection scenario; the record does not confirm a completed GuardDuty test.

### VPC / EC2 / RDS networking lab

A VPC learning environment using the `172.30.0.0/16` range. Work included configuring network access and resolving a MySQL connectivity issue involving port `3306` and the relationship between the web and database security groups.

## Priority areas for continued revision

Based on recent practice sessions, the topics that have needed the most targeted reinforcement are:

- Route 53 private hosted zone resolution, calculated health checks, Evaluate Target Health, geolocation fallback and DNS failover.
- Lambda reserved versus provisioned concurrency.
- API Gateway stage and method caching.
- DynamoDB Global Secondary Indexes versus Local Secondary Indexes, including consistency and query constraints.
- Fargate storage and persistence patterns.
- Application integration patterns, including queues, pub/sub and streaming.

This is a revision priority list, not a definitive assessment of exam readiness.
