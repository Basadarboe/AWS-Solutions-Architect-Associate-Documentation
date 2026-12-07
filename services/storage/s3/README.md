# Amazon Simple Storage Service (S3)

**Recorded status: Hands-on**

## What I studied

S3 is object storage. My learning covered bucket configuration, access control, encryption, versioning, lifecycle management, public-access protection and its use as an application asset and backup store.

## Practical experience

I created and configured S3 buckets for the WordPress architecture:

- `mywordpressbucket4code` — used for WordPress code backup and synchronisation.
- `mywordpressbucket4media` — used for WordPress media storage.

Configuration and security work included:

- Server-side encryption using SSE-S3.
- Bucket versioning.
- S3 Block Public Access.
- Bucket permissions and access policies.
- Lifecycle management settings.
- Access from EC2 through an attached IAM role in the lab environment.

## Architecture context

S3 was used to separate object storage from the EC2 application tier. The media bucket was connected to CloudFront so that media delivery did not depend solely on the web instances.

## Further practice

- Compare S3 Standard, Intelligent-Tiering, Standard-IA, One Zone-IA and Glacier storage classes.
- Practice lifecycle transitions and expiration policies with test objects.
- Deepen understanding of bucket policies, IAM policies, access points and presigned URLs.
- Study replication, Object Lock and event notifications.
