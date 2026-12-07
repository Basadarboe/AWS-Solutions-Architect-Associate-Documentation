# Project: VPC, EC2 and RDS networking lab

**Recorded status: Completed learning lab**

## Objective

Configure and troubleshoot connectivity between an EC2-hosted application tier and an RDS database in a VPC environment.

## Environment notes

- VPC CIDR used in the later lab: `172.30.0.0/16`.
- EC2 web-tier security group: referred to during the lab as `webdmz`.
- Database: MySQL on Amazon RDS.
- Database port: TCP `3306`.

## Work completed

- Worked with VPC and subnet configuration.
- Configured Security Groups and reviewed network access rules.
- Connected EC2 and RDS within the intended VPC environment.
- Investigated a failed MySQL connection and corrected the relevant network/security-group configuration.
- Resolved confusion caused by selecting or comparing resources across different VPC environments.

## Key lesson learnt

When troubleshooting database connectivity, verify the VPC and subnet relationship first, then inspect routing and the database security groups inbound rule. The source should be the intended application security group where possible, rather than a broad public CIDR.
