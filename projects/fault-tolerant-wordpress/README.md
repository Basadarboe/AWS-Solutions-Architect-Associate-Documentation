# Project: Fault-tolerant WordPress infrastructure on AWS

**Recorded status: Completed learning project**

## Objective

Build a WordPress learning environment with separate compute, database, object-storage and content-delivery components, while improving availability through load balancing and Auto Scaling.

## Architecture components

| Component | Role in the project |
|---|---|
| Amazon EC2 (Amazon Linux 2023) | Runs the WordPress web application |
| Application Load Balancer (`MyALB4WP`) | Distributes incoming HTTP traffic across registered web instances |
| Auto Scaling Group | Maintains the intended two-instance web tier |
| Amazon RDS for MySQL | Stores WordPress relational data |
| Amazon S3 (`mywordpressbucket4code`) | Stores WordPress code backup/synchronisation content |
| Amazon S3 (`mywordpressbucket4media`) | Stores media objects |
| Amazon CloudFront | Delivers media from the S3 origin |
| IAM instance role | Grants the EC2 workload access to the required S3 resources in the lab |

## Implementation notes

- Used Amazon Linux 2023 on EC2 and configured Apache/PHP dependencies.
- Installed and configured WordPress.
- Connected WordPress to the RDS database using the database endpoint and application configuration.
- Configured S3 buckets for code and media responsibilities.
- Configured CloudFront to deliver media stored in S3.
- Created an internet-facing Application Load Balancer across three Availability Zones in `us-east-1`.
- Configured a target-group health-check path of `/healthy.html`.
- Set the Auto Scaling Group capacity to a minimum and maximum of two instances for the intended steady-state lab design.

## Troubleshooting and lessons learned

The Auto Scaling Group initially launched 13 instances rather than the intended two. The issue was traced to health-check configuration. After correcting the health-check setup, the desired two-instance arrangement was achieved.

The EC2-to-RDS connection also required attention to VPC placement and Security Group rules for MySQL on port `3306`.

An earlier Amazon Linux installation script using `yum` did not work as expected. The setup was corrected using `dnf` and the appropriate service-management commands.

## Architecture flow

```mermaid
flowchart TD
    U[Web users] --> ALB[Application Load Balancer]
    ALB --> EC2A[EC2 WordPress instance A]
    ALB --> EC2B[EC2 WordPress instance B]
    ASG[Auto Scaling Group] -. manages .-> EC2A
    ASG -. manages .-> EC2B
    EC2A --> RDS[(RDS MySQL)]
    EC2B --> RDS
    EC2A --> S3C[(S3 code bucket)]
    EC2B --> S3C
    MEDIA[(S3 media bucket)] --> CF[CloudFront]
    CF --> U
```

## Skills demonstrated

- EC2 provisioning and Linux web-server configuration.
- Application Load Balancer and target-group configuration.
- Auto Scaling configuration and health-check troubleshooting.
- VPC and Security Group troubleshooting.
- RDS connectivity and WordPress database configuration.
- S3 bucket security and workload access through IAM.
- CloudFront integration with S3.

## Scope

This was a learning/test environment. The documentation records the components and configuration described during the project; it does not claim production-grade security review, measured availability or formal load testing.

## Suggested evidence to add

- Sanitised architecture diagram.
- Screenshots of ALB target health and Auto Scaling Group desired/minimum/maximum capacity.
- Redacted S3 bucket configuration screenshots.
- A short test record showing instance replacement or health-check recovery.
