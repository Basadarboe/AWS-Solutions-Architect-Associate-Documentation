# Resilience, backup and disaster recovery

**Recorded status: Studied / revised**

## Concepts covered

My SAA learning has included fault tolerance, redundancy, backup and recovery considerations, failover, active-active and active-passive approaches, and the importance of designing around failure rather than assuming a component will remain available.

The practical WordPress architecture used multiple Availability Zones, an Application Load Balancer and an Auto Scaling Group. The RDS labs separately explored Multi-AZ and read-replica patterns.

## Important design distinctions

- High availability reduces service interruption from component or Availability Zone failure; it does not replace backups.
- Backups support recovery from data loss or corruption; a replica can also replicate unwanted changes.
- Multi-AZ database deployment is primarily a high-availability mechanism, whereas read replicas primarily support read scaling.
- Disaster recovery choices involve recovery time objective (RTO), recovery point objective (RPO), cost and operational complexity.

## Further practice

- Compare backup and restore, pilot light, warm standby and multi-site strategies.
- Assign example RTO/RPO targets to a sample application.
- Practice restoring from an RDS backup and an S3 version.
- Create a failure-mode table for the WordPress architecture.
