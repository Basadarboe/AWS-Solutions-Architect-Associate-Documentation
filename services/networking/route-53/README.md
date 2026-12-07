# Amazon Route 53

**Recorded status: Studied / revised; practical deployment not confirmed**

## What I studied

Route 53 is AWS's DNS and domain-routing service. My SAA-C03 learning has concentrated on DNS resolution, hosted zones, record types, routing policies, health checks and DNS failover.

## Topics covered

- Public and private hosted zones.
- Common DNS records and Alias records.
- TTL and DNS caching.
- Simple, weighted, latency-based, geolocation and failover routing policies.
- Health checks and calculated health checks.
- Evaluate Target Health and Alias-record health evaluation.
- Private hosted zone resolution and the importance of VPC association and DNS settings.
- Geolocation matching and the role of a default location record as a fallback.
- DNS failover behaviour and the effect of cached answers.
- NODATA responses: a DNS response indicating that the queried name exists but there is no record of the requested type, distinct from NXDOMAIN (name does not exist).

## Current revision focus

Recent scenario practice has targeted private hosted zone resolution, calculated health checks, Evaluate Target Health, geolocation fallback and DNS failover. These remain priority topics for further question practice.

## Practical experience boundary

The learning record confirms detailed study and scenario-based assessment, but does not confirm that I have independently deployed a production Route 53 configuration. This page therefore does not claim a hands-on Route 53 project.

## Further practice

- Create a public hosted zone and test Alias and CNAME use cases.
- Create a private hosted zone associated with a test VPC and verify resolver behaviour from an EC2 instance.
- Model failover and weighted routing with health checks.
- Record how TTL affects migration and DNS cutover planning.
