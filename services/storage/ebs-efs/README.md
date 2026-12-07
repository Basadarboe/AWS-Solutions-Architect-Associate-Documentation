# Amazon EBS and Amazon EFS

**Recorded status: EBS hands-on in EC2 labs; EFS studied**

## What I studied

This area compares block storage and shared file storage:

- **Amazon EBS** provides block storage volumes for use with EC2. My EC2 labs included attaching and working with EBS-backed instances and understanding volume use.
- **Amazon EFS** provides elastic shared file storage that can be mounted by multiple compute clients. I studied its role in shared application storage and how it differs from EBS and S3.

## Practical experience

My EC2 work included EBS concepts and volumes as part of instance deployment and management. The available project record does not confirm a completed multi-instance EFS mount or performance benchmark, so EFS is recorded as studied rather than hands-on.

## SAA comparison points

| Characteristic | EBS | EFS | S3 |
|---|---|---|---|
| Storage model | Block | Shared file | Object |
| Typical use | EC2-attached disks, boot/data volumes | Shared Linux file system | Objects, media, backups and data lakes |
| Access pattern | Attached to EC2 (with specific multi-attach options) | Network file-system mount | API/object access |

## Further practice

- Create and resize a test EBS volume; practise snapshots and encryption.
- Compare gp3, io2 and throughput-oriented options.
- Mount EFS from two EC2 instances in separate Availability Zones.
- Review EFS performance modes, throughput modes and lifecycle management.
