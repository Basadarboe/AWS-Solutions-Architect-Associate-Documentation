# High availability, load balancing and scaling

**Recorded status: Hands-on**

## Concepts studied

- High availability through redundancy across Availability Zones.
- Elastic Load Balancing and Application Load Balancers.
- Auto Scaling Groups and desired/minimum/maximum capacity.
- Health checks and replacement of unhealthy instances.
- Horizontal scaling and separation of compute, database and object-storage tiers.
- Active-active and active-passive approaches at a conceptual level.

## Practical implementation

In the WordPress project, I configured:

- An internet-facing Application Load Balancer named `MyALB4WP`.
- Three Availability Zones in `us-east-1`.
- An Auto Scaling Group intended to maintain two EC2 instances.
- A target-group health-check path of `/healthy.html`.
- A health-check configuration that was adjusted after unexpected scaling activity.

The issue demonstrated how health-check configuration affects instance registration and Auto Scaling behaviour. After troubleshooting, the intended two-instance capacity was achieved.

## Further practice

- Compare ALB, NLB and Gateway Load Balancer use cases.
- Practice target group health checks, cross-zone load balancing and deregistration delay.
- Test an instance failure and observe replacement.
- Compare target tracking, step scaling and scheduled scaling.
