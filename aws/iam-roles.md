# AWS IAM Roles and Permissions

## Overview
AWS Identity and Access Management (IAM) helps securely manage access to AWS services and resources used in the Bank Application DevOps project.

## IAM Usage
IAM can be used to control access for:
- EC2 instances
- Amazon EKS (if used)
- Docker and Kubernetes deployment workflows
- Jenkins integration with AWS services

## IAM Best Practices
1. Follow the principle of least privilege.
2. Assign only the permissions required for each task.
3. Prefer IAM roles over storing AWS access keys on servers.
4. Never upload AWS access keys, secret keys, or credentials to GitHub.
5. Review and rotate credentials when necessary.

## Example Roles

| Role | Purpose |
|---|---|
| EC2 Instance Role | Allows an EC2 instance to access approved AWS services |
| Jenkins IAM Role | Allows Jenkins to perform approved AWS deployment tasks |
| EKS Node Role | Allows EKS worker nodes to interact with required AWS services |

*These are example roles. Document only the roles and permissions actually configured in your AWS environment.*

## Security Note
Do not store passwords, access keys, secret keys, private keys, or other sensitive credentials in this repository.
