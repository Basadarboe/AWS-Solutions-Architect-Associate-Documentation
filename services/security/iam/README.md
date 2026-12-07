# AWS Identity and Access Management (IAM)

**Recorded status: Hands-on**

## What I studied

IAM controls authentication and authorisation for AWS identities and resources. My learning has focused on users, groups, roles, policies, permission boundaries in principle, service permissions and least-privilege design.

## Practical experience

- Completed IAM labs involving users, roles and policies.
- Worked with permissions required by AWS resources and services.
- Attached an IAM role to EC2 in the WordPress lab to permit access to S3.
- Investigated an over-permissive IAM test user in the AWS security dissertation.
- Considered privilege escalation as a test scenario and examined the security implications of excessive permissions.

## Security principles reinforced

- Grant only the permissions required for a defined task.
- Prefer IAM roles and temporary credentials for workloads over long-lived access keys.
- Separate identity policies from resource policies and understand how they interact.
- Review policies for unintended wildcard actions and resources.
- Use logging and security findings to investigate suspicious activity.

## Further practice

- Write least-privilege policies for EC2-to-S3 access.
- Compare identity-based and resource-based policies.
- Study permission boundaries, session policies, SCPs and role trust policies.
- Practice cross-account role assumption and service-linked roles.
