# Amazon CloudFront

**Recorded status: Hands-on**

## What I studied

CloudFront is a content delivery network (CDN) that caches and serves content through edge locations. My learning covered its role in reducing latency and supporting content delivery from origins such as S3 and web applications.

## Practical experience

- Created a CloudFront distribution for media stored in the WordPress S3 media bucket.
- Connected the media-delivery layer to S3 rather than relying exclusively on the EC2 web tier.
- Used the distribution as the delivery endpoint for media in the learning project.

## Architecture context

The WordPress project used an S3 media bucket as the origin and CloudFront as the delivery layer. This separated media storage and distribution from the application compute layer.

## Further practice

- Compare S3 origin access control (OAC) with public bucket access.
- Configure cache behaviours, TTLs and invalidations.
- Study origin groups, failover and custom error responses.
- Review signed URLs/cookies and geographic restrictions.
