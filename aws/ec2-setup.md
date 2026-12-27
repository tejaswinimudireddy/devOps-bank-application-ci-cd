```markdown
# AWS EC2 Infrastructure Setup

## Overview

AWS EC2 provides the virtual machines required to configure and run the DevOps tools used in the Bank Application deployment project.

## Infrastructure Components

- Jenkins Server – CI/CD pipeline automation.
- Ansible Server – Configuration management and deployment automation.
- Docker Host – Docker image and container management.
- Kubernetes Server – Container orchestration.

## Setup Steps

1. Log in to the AWS Management Console.
2. Open the EC2 dashboard.
3. Launch an EC2 instance.
4. Select a suitable Amazon Machine Image (AMI).
5. Choose an instance type.
6. Configure the key pair.
7. Configure the security group.
8. Launch the instance.
9. Connect to the instance using SSH.
10. Install and configure the required DevOps tools.

## Security Considerations

- Use SSH keys for secure access.
- Restrict inbound traffic to trusted IP addresses.
- Follow the principle of least privilege.
- Do not upload private keys or AWS credentials to GitHub.

## Note

Update this documentation with your actual EC2 instance configuration, operating system, and security group rules.
```
