# Analytics and caching: Redshift, ElastiCache and EMR

**Recorded status: Studied / revised; practical deployments not confirmed**

## Services covered

- **Amazon Redshift** — managed data warehouse for analytical SQL workloads.
- **Amazon ElastiCache** — managed in-memory caching using supported cache engines, commonly used to reduce database load and improve response times.
- **Amazon EMR** — managed big-data processing platform for supported frameworks and distributed data workloads.

## Learning context

These services were included in my broader SAA study of database selection, analytics, caching strategies and data-processing use cases. The learning record confirms that I reviewed their roles and use cases; it does not confirm that I deployed them in a lab.

## Further practice

- Compare Redshift with RDS and DynamoDB by workload.
- Model a cache-aside pattern and consider cache invalidation and TTL.
- Compare ElastiCache use cases with database read replicas and application-level caching.
- Identify when EMR is appropriate for distributed processing rather than transactional application workloads.
