```markdown
# Ansible Configuration Management

This directory contains Ansible inventory files and playbooks used to automate Docker operations and application deployment.

## Project Tasks

- Configure Ansible to connect to remote hosts using SSH.
- Manage Docker on the remote Docker host.
- Create Docker images using Ansible playbooks.
- Push Docker images to Docker Hub.
- Automate image and container creation.
- Integrate Ansible with Jenkins for deployment automation.

## Files

| File | Purpose |
|---|---|
| `hosts` | Defines remote Docker and Kubernetes hosts. |
| `create_image.yaml` | Automates Docker image creation. |
| `deploy_application.yaml` | Used for application deployment automation. |

## Requirements

- Ansible installed on the control node.
- SSH connectivity to managed hosts.
- Docker installed on the Docker host.
- Docker Hub credentials configured securely.

## Note

Update inventory IP addresses, usernames, image names, and credentials according to your actual environment. Never commit passwords or private SSH keys to GitHub.
```
