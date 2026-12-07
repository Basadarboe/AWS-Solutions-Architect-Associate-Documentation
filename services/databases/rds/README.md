# Amazon Relational Database Service (RDS)

**Recorded status: Hands-on**

## Learning and experience

I deployed a MySQL RDS database, configured Multi-AZ, created a read replica and connected an EC2-hosted WordPress application to RDS using its endpoint and application database configuration. I also troubleshot connectivity involving VPC placement and Security Group rules for TCP port `3306`.

## Key distinction

Multi-AZ is primarily an availability and failover mechanism; read replicas are primarily used to scale read workloads. They address different design requirements.

## Further practice

Practise automated backups and point-in-time recovery, encryption, parameter groups, subnet groups and RDS Proxy.
