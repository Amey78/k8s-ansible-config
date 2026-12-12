# Ansible Architecture and Roles

```mermaid
flowchart LR
  AWS[AWS EC2 API] -->|amazon.aws.aws_ec2 filters tags| Inventory[role_worker dynamic group]
  Playbook[playbooks/site.yml] -->|become true| Setup[node-setup]
  Playbook -->|become true| Exporter[node-exporter]
  Playbook -->|delegated localhost, no become| Prom[prometheus-config]
  Playbook -->|delegated localhost, no become| Alert[alertmanager-config]
  Inventory --> Playbook
  Setup --> Containerd[containerd + sysctl]
  Exporter --> NodeExp[Node Exporter systemd service :9100]
  Prom --> Generated[ignored ansible/generated/]
  Alert -->|SLACK_WEBHOOK_URL| Generated
```

## Inventory

The `amazon.aws.aws_ec2` inventory plugin queries only running instances in `ap-south-1` tagged `Project=Capstone5` and `Role=worker`. `keyed_groups` creates `role_worker`; `compose` chooses each private IP as the SSH host. This depends on valid AWS credentials, network reachability and SSH access; local syntax checks do not contact AWS.

The EKS managed node group uses Amazon Linux 2023 x86_64. Ensure Terraform instance tags remain exactly aligned with inventory filters or Ansible will not select the nodes.

## Tasks and privileges

`site.yml` runs remote roles as an administrator because package, systemd and sysctl changes need root. The two configuration roles are delegated to localhost and explicitly disable `become`; generated files are owned by the local invoking user. Prometheus YAML is mode `0644`; the Slack-containing AlertManager file is mode `0600`.

### node-setup

- Uses Ansible's package abstraction to ensure `containerd` is present and starts/enables the system service.
- Creates the conventional `/etc/containerd` directory without replacing EKS-managed containerd configuration.
- Uses `ansible.posix.sysctl` to disable IPv4 source routing and redirects.

### node-exporter

- Creates a non-login `node-exporter` system user.
- Downloads pinned upstream Node Exporter `1.8.2` for x86_64/ARM64 and installs it under `/usr/local/bin`.
- Installs and enables a systemd unit running as that unprivileged user on the default port 9100.

For production, verify upstream release provenance/checksums and restrict network access to TCP 9100 to Prometheus. The current task pins the version but does not independently verify a checksum.

### prometheus-config

Renders `prometheus.yml.j2` with private IPs from `role_worker`, plus service endpoints and the Pod Restart High rule. Files are written under ignored `ansible/generated/`. This task generates artifacts only; it does not deploy them into the kube-prometheus-stack release.

### alertmanager-config

Asserts that `SLACK_WEBHOOK_URL` exists, renders the Slack receiver template with `no_log`, and stores the result under ignored generated output with mode `0600`. The playbook does not configure Ansible Vault today. Do not put the value in Git, a playbook, terminal history or an unencrypted vars file.

## Safe validation

From Ubuntu WSL:

```bash
cd /mnt/c/Users/ameyp/OneDrive/Desktop/Capstone5/k8s-ansible-config/ansible
export PATH="$HOME/.local/bin:$PATH"
export ANSIBLE_CONFIG="$PWD/ansible.cfg"
ansible-playbook --syntax-check -i /tmp/capstone-test-inventory.ini playbooks/site.yml
ansible-playbook --list-tasks -i /tmp/capstone-test-inventory.ini playbooks/site.yml
```

The test inventory contains no hosts, so these checks validate parsing and role expansion, not actual EC2 configuration. Do not run `ansible-playbook` against AWS without the owner's explicit approval.
