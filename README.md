# DevOps Case Study: Ansible Automation

**Author:** Rutuja Waghchoure  
**Project:** Automated web application deployment using Ansible, Docker, and Kubernetes (K3s)

## Overview

This project demonstrates how Ansible can automate the setup of a lightweight Kubernetes environment and deploy a containerized web application. The playbook installs K3s on an Ubuntu target, copies the Kubernetes manifests, and applies them to the cluster.

The repository also includes a Dockerfile and a small static web page that can be built into a container image.

## Architecture

1. Ansible connects to an Ubuntu server over SSH.
2. The playbook installs K3s if it is not already installed.
3. Ansible copies the Kubernetes Deployment and Service manifests.
4. The playbook applies the manifests using the K3s kubectl command.
5. Kubernetes runs two Nginx application replicas and exposes the service through NodePort 30080.

## Repository structure

```text
DevOps-Ansible-Automation/
├── ansible.cfg
├── inventory.ini.example
├── site.yml
├── Dockerfile
├── index.html
├── Deployment.yaml
├── service.yaml
└── README.md
```

## Requirements

- Ansible installed on your control machine
- An Ubuntu 22.04/24.04 target server
- SSH access to the target server
- A user with sudo privileges
- Network access from the target server to download K3s and container images

## 1. Configure the inventory

Copy the example inventory:

```bash
cp inventory.ini.example inventory.ini
```

Edit `inventory.ini` and replace the example IP and username with your server details. Do not commit private keys, passwords, or real production inventory details.

## 2. Check connectivity

```bash
ansible webservers -m ping
```

If SSH uses a non-default private key, add its path to your local Ansible configuration or pass it with `--private-key`.

## 3. Run the automation

From the project directory:

```bash
ansible-playbook site.yml
```

The playbook performs the following tasks:
- Installs K3s when it is not already present.
- Ensures the K3s service is running.
- Creates a project directory on the target.
- Copies the Kubernetes Deployment and Service manifests.
- Applies both manifests to the cluster.

## 4. Verify deployment

Connect to the target server and run:

```bash
sudo k3s kubectl get nodes
sudo k3s kubectl get deployments
sudo k3s kubectl get pods
sudo k3s kubectl get services
```

The deployment is configured for two replicas. The service uses NodePort **30080**. If the server firewall and cloud security group allow that port, open:

```text
http://<SERVER_PUBLIC_IP>:30080
```

The Kubernetes manifest currently uses the official Nginx image as a reproducible example. The included Dockerfile builds the custom static page separately; publishing and configuring a custom image in the cluster would require an image registry or importing the image into K3s containerd.

## 5. Build the sample web image (optional)

On a machine with Docker installed:

```bash
docker build -t rutuja-web-app:v1 .
docker run --rm -p 8080:80 rutuja-web-app:v1
```

Open `http://localhost:8080` to view the sample page.

## Cleanup

To remove the deployed Kubernetes resources:

```bash
sudo k3s kubectl delete -f ~/devops-ansible-automation/Deployment.yaml
sudo k3s kubectl delete -f ~/devops-ansible-automation/service.yaml
```

To uninstall K3s from the target server, use its uninstall script only when you intend to remove the cluster and all workloads:

```bash
sudo /usr/local/bin/k3s-uninstall.sh
```

## Notes

- This is a learning/demo project, not a production-ready cluster.
- Restrict SSH and NodePort access using firewall/security-group rules.
- Keep private keys, passwords, cloud credentials, and real server IPs out of Git.
- Review the inventory and target hosts before running a playbook with elevated privileges.

## Learning outcomes

- Understanding Ansible inventories, playbooks, tasks, and privilege escalation
- Automating server configuration over SSH
- Understanding Docker image builds
- Deploying Kubernetes workloads and exposing services
- Verifying and cleaning up a deployment
