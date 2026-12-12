# Capstone 5 - Ansible Worker Configuration

This repository configures EKS worker nodes and renders Prometheus and AlertManager configuration on the Ansible controller. The intended worker image is Amazon Linux 2023 x86_64, matching the packaged Terraform node group.

## Role flow

| Role | Runs on | Responsibility |
|---|---|---|
| `node-setup` | `role_worker` | Ensure containerd is installed/running; disable selected unsafe IPv4 source-route/redirect sysctls. |
| `node-exporter` | `role_worker` | Install pinned Node Exporter binary as a non-login system user and enable its systemd unit on port 9100. |
| `prometheus-config` | Ansible controller (`localhost`) | Render scrape targets from inventory and the pod-restart alert rule into ignored `ansible/generated/`. |
| `alertmanager-config` | Ansible controller (`localhost`) | Require the Slack webhook and render a mode-0600 AlertManager file into ignored `ansible/generated/`. |

The playbook has `become: true` for remote worker administration. Delegated localhost file tasks explicitly use `become: false`, so generated files belong to the invoking local user rather than root.

See [Ansible architecture and role details](docs/ansible-architecture.md) for the execution flow and configuration boundaries.

## Dynamic Inventory

`ansible/inventory/aws_ec2.yml` uses the `amazon.aws.aws_ec2` plugin, region `ap-south-1`, and filters for running EC2 instances with `Project=Capstone5` and `Role=worker`. It creates the `role_worker` group and connects to private IP addresses. The platform Terraform node group sets the matching tags on EC2 launch-template resources.

AWS discovery requires AWS credentials and network access. No AWS inventory query or playbook execution is included in local validation.

## Slack handling and Vault status

The play reads `SLACK_WEBHOOK_URL` from the controller environment. No webhook or vault password is committed. This project does not currently have an encrypted Vault file or `vault_password_file` configured; use Ansible Vault only after the owner has created and securely stored the actual credential. Common vault-password filenames are ignored by `.gitignore`. The AlertManager template task suppresses secret-bearing output, and its generated file has mode `0600`.

In Ubuntu WSL, set the value without echoing it to the terminal:

```bash
read -rsp "Slack webhook: " SLACK_WEBHOOK_URL
export SLACK_WEBHOOK_URL
echo
```

## Install and validate (Ubuntu WSL)

```bash
cd /mnt/c/Users/ameyp/OneDrive/Desktop/Capstone5/k8s-ansible-config/ansible
export PATH="$HOME/.local/bin:$PATH"
export ANSIBLE_CONFIG="$PWD/ansible.cfg"
ansible-galaxy collection install -r requirements.yml
printf '[role_worker]\n' > /tmp/capstone-test-inventory.ini
ansible-playbook --syntax-check -i /tmp/capstone-test-inventory.ini playbooks/site.yml
ansible-playbook --list-tasks -i /tmp/capstone-test-inventory.ini playbooks/site.yml
```

The static inventory exercises syntax and task expansion only; it does not prove that tasks succeed on an EC2 host. `generated/`, retry files, private keys, `.env`, and vault-password files are excluded by `.gitignore`.

## Limitations

Generated Ansible files are not automatically installed into the kube-prometheus-stack release. They are configuration artifacts to review and integrate during the monitoring deployment. Use the GitOps repository's [monitoring guide](https://github.com/Amey78/k8s-gitops-config/blob/main/docs/monitoring-guide.md) to understand the current Helm-based monitoring configuration.
