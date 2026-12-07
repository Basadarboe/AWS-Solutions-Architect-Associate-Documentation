# Amazon RDS and Amazon Aurora

**Recorded status: Hands-on**

## What I studied

My database learning covered managed relational databases, Multi-AZ high availability, read replicas, backup/recovery concepts and Aurora architecture.

## Practical experience

I worked through a database progression in a VPC learning environment:

1. Deployed a MySQL RDS database.
2. Configured RDS Multi-AZ.
3. Created a read replica.
4. Explored moving from MySQL RDS towards Aurora.
5. Worked with Aurora Multi-AZ and replica configuration.

I also connected a WordPress application on EC2 to an RDS MySQL database using the database endpoint and WordPress configuration file.

## Troubleshooting and learning

- Resolved connectivity involving the RDS endpoint, VPC environment and security-group rules for MySQL on port `3306`.
- Investigated an Aurora compatibility/version mismatch where the source MySQL version was `8.4.11` and the target Aurora MySQL version was `8.4.10`.

## Concepts to keep distinct

- **Multi-AZ** is primarily a high-availability/failover capability; it is not the same thing as a read-scaling replica.
- **Read replicas** support read scaling and can have replication lag; they are not a substitute for a Multi-AZ failover design.
- **Aurora** has a cluster architecture with a shared distributed storage layer and writer/reader instances.

## Further practice

- Compare RDS Multi-AZ DB instance deployments and Multi-AZ DB clusters.
- Practice automated backups, point-in-time recovery and encryption.
- Compare Aurora Replicas, RDS read replicas and cross-Region replication.
- Document a controlled failover test and application reconnection behavior.
