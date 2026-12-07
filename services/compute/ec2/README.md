# Amazon EC2

**Recorded status: Hands-on**

## What I studied

Amazon Elastic Compute Cloud (EC2) provides resizable compute capacity. My SAA learning covered instance selection, instance lifecycle, EBS-backed instances, security groups, bootstrapping and the role of EC2 in highly available application architectures.

## Practical experience

- Launched and configured EC2 instances in Amazon Linux environments, including Amazon Linux 2023.
- Connected to instances using SSH and used AWS CLI as part of the labs.
- Configured Security Groups and investigated inbound connectivity.
- Used EC2 user data to automate initial instance configuration.
- Installed Apache HTTP Server and PHP-related packages using `dnf` on Amazon Linux 2023.
- Hosted and configured WordPress on an EC2 web server.
- Integrated EC2 with S3 and an RDS database in the WordPress learning architecture.
- Used an EC2 instance role to grant the instance access to S3 resources in the project environment.

## Relevant troubleshooting

An older installation script using `yum` did not work as expected on the Amazon Linux 2023 environment. I adapted the installation process to use `dnf`, installed the required packages and configured the relevant services with `systemctl`.

## Architecture context

EC2 formed the application compute layer in the fault-tolerant WordPress project. The instances were registered behind an Application Load Balancer and managed by an Auto Scaling Group.

## Further practice

- Compare general purpose, compute optimised, memory optimised and storage optimised families.
- Practise placement groups, purchase options and instance status checks.
- Deepen understanding of launch templates, instance refresh and lifecycle hooks.
- Record a repeatable build script and sanitised architecture diagram.
