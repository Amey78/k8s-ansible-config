# Capstone 5 - Ansible Worker Configuration

This repository configures the EKS worker nodes and prepares Prometheus and AlertManager configuration. The Terraform worker group uses Amazon Linux 2023 x86_64 and tags instances with `Project=Capstone5` and `Role=worker`.

## Required roles

| Role | Execution location | Purpose |
|---|---|---|
| `node-setup` | Tagged EC2 workers | Ensure containerd is installed/running and apply basic IPv4 network hardening. |
| `node-exporter` | Tagged EC2 workers | Install Node Exporter as a non-login system user and enable its systemd service on port 9100. |
| `prometheus-config` | Ansible controller | Render Prometheus scrape targets and pod-restart alert rules into ignored `ansible/generated/`. |
| `alertmanager-config` | Ansible controller | Render Slack receiver configuration into an ignored mode-0600 file. |

The playbook uses the `amazon.aws.aws_ec2` dynamic inventory plugin. It selects running instances in `ap-south-1` with both required tags and connects using private IP addresses.

## Install in Ubuntu WSL

Install Ansible and its Python AWS dependencies:

```bash
sudo apt update
sudo apt install -y pipx python3-venv
pipx ensurepath
pipx install --include-deps ansible-core
pipx inject ansible-core boto3 botocore
```

Open a new WSL terminal, then install the required collections:

```bash
cd /mnt/c/Users/ameyp/OneDrive/Desktop/Capstone5/k8s-ansible-config/ansible
export PATH="$HOME/.local/bin:$PATH"
export ANSIBLE_CONFIG="$PWD/ansible.cfg"
ansible-galaxy collection install -r requirements.yml
```

If the repository is cloned elsewhere, change the `cd` path to the actual clone location.

## Safe syntax validation

Use a temporary empty inventory so validation does not query AWS:

```bash
printf '[role_worker]\n' > /tmp/capstone-test-inventory.ini
ansible-playbook --syntax-check -i /tmp/capstone-test-inventory.ini playbooks/site.yml
ansible-playbook --list-tasks -i /tmp/capstone-test-inventory.ini playbooks/site.yml
```

These commands validate YAML and task expansion only. They do not connect to EC2 or prove that a worker has been configured.

## Running against AWS

AWS inventory discovery requires valid AWS credentials, network access and SSH access to the private worker IPs. Before any real run, the AWS account owner must approve the deployment and costs. Verify the selected inventory first:

```bash
ansible-inventory -i inventory/aws_ec2.yml --graph
```

The playbook also requires a Slack incoming webhook for the AlertManager template. Supply it through the controller environment; never commit it:

```bash
read -rsp "Slack webhook: " SLACK_WEBHOOK_URL
export SLACK_WEBHOOK_URL
echo
```

Run the playbook only after verifying that the dynamic inventory contains the intended Capstone 5 workers:

```bash
ansible-playbook playbooks/site.yml
unset SLACK_WEBHOOK_URL
```

Generated configuration is written to ignored `ansible/generated/`. Prometheus output is a configuration artifact and is not automatically mounted into the GitOps Helm release. The GitOps repository's [monitoring runbook](https://github.com/Amey78/k8s-gitops-config/blob/main/docs/monitoring-guide.md) describes the current monitoring configuration.

## Secrets and generated files

No AWS credentials, Slack webhook, private key or Vault password belongs in Git. The AlertManager generated file is mode `0600` and template output is suppressed with `no_log`. This repository does not currently configure an Ansible Vault password file; use Vault only after setting up secure credential storage.
