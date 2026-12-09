# Capstone 5 - Ansible Worker Automation

This repository configures AWS worker nodes and generates monitoring configuration files for the Capstone 5 platform.

## Roles

- `node-setup`: installs containerd, starts the service and applies basic sysctl hardening.
- `node-exporter`: installs a versioned Node Exporter binary and systemd service.
- `prometheus-config`: creates the Prometheus scrape configuration and restart alert rule on the controller.
- `alertmanager-config`: creates AlertManager configuration securely without committing webhook credentials.

## AWS Dynamic Inventory

[aws_ec2.yml](ansible/inventory/aws_ec2.yml) discovers running instances in `ap-south-1` where:

- `Project=Capstone5`
- `Role=worker`

Instances are grouped as `role_worker`. Private IP addresses are used as `ansible_host`.

## Secure Slack Configuration

Set the webhook only in the local environment or Vault:

```bash
export SLACK_WEBHOOK_URL='https://hooks.slack.com/services/PRIVATE/VALUE'
```

Never add the real value to Git. The playbook reads it from the `SLACK_WEBHOOK_URL` environment variable.

## Ubuntu WSL Validation

```bash
cd /mnt/c/Users/ameyp/OneDrive/Desktop/Capstone5/k8s-ansible-config/ansible
export PATH="$HOME/.local/bin:$PATH"
export ANSIBLE_CONFIG="$PWD/ansible.cfg"
ansible-galaxy collection install -r requirements.yml
ansible-playbook --syntax-check -i /tmp/test-inventory.ini playbooks/site.yml
ansible-playbook --list-tasks -i /tmp/test-inventory.ini playbooks/site.yml
```

Real AWS execution is intentionally not performed from this workspace.
