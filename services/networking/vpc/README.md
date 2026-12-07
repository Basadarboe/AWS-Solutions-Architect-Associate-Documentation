# Amazon Virtual Private Cloud (VPC)

**Recorded status: Hands-on**

## What I studied

VPC provides logically isolated networking for AWS resources. My work covered CIDR ranges, subnets, route and access-control concepts, Security Groups, Network ACLs, Availability Zones and connectivity between application and database tiers.

## Practical experience

- Created and worked within VPC environments, including a lab using `172.30.0.0/16`.
- Worked with subnet and IP-address planning.
- Configured and compared Security Groups and Network ACLs.
- Investigated public/private network access and inbound/outbound rules.
- Connected EC2 web-tier resources to an RDS database in the same VPC environment.
- Diagnosed a MySQL connection failure on TCP port `3306`, including checking VPC placement and the web/database security-group relationship.
- Worked with multiple Availability Zones in the WordPress architecture.

## Practical lesson

A valid database endpoint does not by itself guarantee connectivity. The client and database must have compatible network placement and routing, and the database security group must permit the required traffic from the intended source. In the lab, reviewing the VPC and security-group configuration resolved the connection issue.

## Further practice

- Build a three-tier VPC with public, application-private and database-private subnets across two or three Availability Zones.
- Add and document route tables, Internet Gateway and NAT Gateway behaviour.
- Practise VPC endpoints, peering, Transit Gateway and hybrid connectivity.
- Document NACL stateless behaviour versus Security Group statefulness.
