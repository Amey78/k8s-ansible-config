# Capstone 5 - Ansible Worker Configuration

This repository contains the Ansible playbook, dynamic inventory and four roles used for worker setup and monitoring configuration.

## Clone and install

Run these commands in Ubuntu WSL:

```bash
git clone https://github.com/Amey78/k8s-ansible-config.git
cd k8s-ansible-config/ansible

sudo apt update
sudo apt install -y pipx python3-venv
pipx ensurepath
export PATH="$HOME/.local/bin:$PATH"
pipx install --include-deps ansible-core
pipx inject ansible-core boto3 botocore

export ANSIBLE_CONFIG="$PWD/ansible.cfg"
ansible-galaxy collection install -r requirements.yml
```

## Roles

| Role | Purpose |
|---|---|
| node-setup | Installs/starts containerd and applies basic IPv4 network hardening. |
| node-exporter | Installs Node Exporter as a non-login service on port 9100. |
| prometheus-config | Renders Prometheus service/node scrape targets and the pod-restart alert rule. |
| alertmanager-config | Renders the Slack receiver configuration with restricted file permissions. |

## Check the playbook

Use an empty inventory for syntax and task checks. These commands do not query AWS:

```bash
printf '[role_worker]\n' > /tmp/capstone-test-inventory.ini
ansible-playbook --syntax-check -i /tmp/capstone-test-inventory.ini playbooks/site.yml
ansible-playbook --list-tasks -i /tmp/capstone-test-inventory.ini playbooks/site.yml
```

## AWS dynamic inventory

The inventory selects running EC2 instances in ap-south-1 with these tags:

- Project=Capstone5
- Role=worker

It connects to each worker using its private IP address. Check the inventory before running the playbook:

```bash
ansible-inventory -i inventory/aws_ec2.yml --graph
```

AWS credentials, network access and SSH access to the worker nodes are required.

## Run the playbook

The AlertManager role requires the Slack webhook in the controller environment. Set SLACK_WEBHOOK_URL before running the playbook:

```bash
export SLACK_WEBHOOK_URL='<SLACK_WEBHOOK_URL>'
ansible-playbook playbooks/site.yml
unset SLACK_WEBHOOK_URL
```

Replace the placeholder with the webhook value. Do not store it in Git.

Prometheus and AlertManager configuration files are written under ansible/generated/. These files are local generated output and are excluded from Git. The Prometheus file is not automatically mounted into the GitOps Helm release.
