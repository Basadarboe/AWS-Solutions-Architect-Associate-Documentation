# AWS Solutions Architect Associate — Learning & Practical Documentation

A structured record of my AWS Solutions Architect Associate (SAA-C03) learning, practical labs and architecture projects. The repository is organised by AWS service and architecture topic, with project write-ups linking the services together.

> **Accuracy note:** This repository distinguishes hands-on implementation from theoretical study and exam revision. A service appearing here does not automatically mean I have deployed it. Each page states the level of experience supported by my learning record.

## Learning status key

| Status | Meaning |
|---|---|
| **Hands-on** | I have described completing a lab or configuring the service in an AWS environment. |
| **Studied / revised** | I have covered the service or concept through course material, notes or SAA-C03 scenario practice. |
| **Needs further validation** | The topic has been mentioned or briefly explored, but depth of understanding or practical implementation has not yet been demonstrated. |

## Repository structure

```text
.
├── README.md
├── LEARNING-TRACKER.md
├── PUSH-TO-GITHUB.md
├── services/
│   ├── compute/ec2/
│   ├── networking/vpc/ and route-53/
│   ├── storage/s3/, ebs/ and efs/
│   ├── databases/rds/, aurora/, dynamodb/, redshift/ and elasticache/
│   ├── analytics/emr/
│   ├── security/iam/, cloudtrail/, config/, security-hub/ and guardduty/
│   ├── monitoring/cloudwatch/
│   ├── content-delivery/cloudfront/
│   └── application-integration/lambda/, api-gateway/, sqs/, sns/, kinesis/,
│       step-functions/, swf/, fargate/, elastic-transcoder/ and
│       web-identity-federation/
├── architecture/
├── projects/
└── exam-preparation/
```

Some overview pages group related services for comparison; individual service folders contain the service-specific learning record.

## Practical projects documented

1. **Fault-tolerant WordPress infrastructure** — EC2, Application Load Balancer, Auto Scaling, RDS, S3 and CloudFront.
2. **AWS security dissertation test environment** — IAM security scenarios, CloudTrail, AWS Config and Security Hub.
3. **VPC, EC2 and RDS networking lab** — VPC addressing, network controls and database connectivity troubleshooting.

## How to use this repository

- Start with [LEARNING-TRACKER.md](LEARNING-TRACKER.md) for a consolidated view of current coverage.
- Open a service folder for service-specific notes and the practical experience associated with it.
- Use the project pages to see how multiple services were combined into working architectures.
- Update each page as new labs, diagrams, deployment evidence and exam topics are completed.

## Scope and honesty

This is a learning portfolio, not a claim of professional production ownership. The documented environments were learning/test environments. No AWS credentials, private keys, account IDs or other secrets should be committed to this repository.
