# Linux Server Automation with Ansible

A small infrastructure automation project that configures an Ubuntu server over SSH. Ansible installs a Python health API, runs it as a restricted systemd service, and configures UFW so the API is reachable on port `8080`.

## Why this project

Manual server setup is easy to repeat inconsistently. This project keeps the desired configuration in code so the same steps can be applied again and reviewed before they change a server.

## Architecture

```text
Ansible controller (your workstation)
        │ SSH
        ▼
Ubuntu Server VM
  ├── UFW firewall: allow SSH and TCP/8080
  ├── systemd service: status-api
  └── Python health API: 0.0.0.0:8080
```

## Tools and their roles

- **Ansible** applies configuration over SSH using YAML playbooks and reusable roles.
- **systemd** keeps the API running, starts it at boot, and restarts it after a crash.
- **UFW** manages the host firewall with explicit inbound rules.
- **Python standard library** serves `/health`; no third-party application packages are required.
- **Ubuntu Server VM** is the disposable target host. No cloud account is needed.

## Prerequisites

- An Ubuntu Server 24.04 VM with a network address reachable from your workstation.
- An SSH user with sudo access on the VM.
- Ansible Core on the workstation and the `community.general` collection (for UFW).
- SSH public-key access from the workstation. Do not put passwords or private keys in this repository.

On an Arch Linux workstation, create an isolated Ansible environment from the project directory:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

To run the same static checks as CI, install the development dependencies too:

```bash
python -m pip install -r requirements-dev.txt
ansible-galaxy collection install -r requirements.yml
ansible-playbook -i .github/ci-inventory.ini playbook.yml --syntax-check
ansible-lint playbook.yml roles/status_api
```

For this lab, use VirtualBox NAT port forwarding: host `127.0.0.1:2222` to guest port `22`. The API port is not forwarded to the workstation. Install your workstation's public key on the VM and verify SSH access:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub -p 2222 kirko@127.0.0.1
ssh -i ~/.ssh/id_ed25519 -p 2222 kirko@127.0.0.1
```

The second command should open a VM shell without asking for the VM user's SSH password. Exit the shell before running Ansible. The sudo password is still requested by `-K`.

## Configure

1. Copy `inventory.ini.example` to `inventory.ini` and set the VM address and SSH user.
2. Copy `group_vars/all.yml.example` to `group_vars/all.yml`. Set `status_api_admin_cidr` to the source address seen by the VM for administrator connections. In this VirtualBox NAT lab it is `10.0.2.2/32`; for another network, identify the correct source address and use a single-host CIDR. Avoid `0.0.0.0/0` for SSH.
3. Install the collection:

   ```bash
   ansible-galaxy collection install -r requirements.yml
   ```

4. Check connectivity and inspect the planned changes:

   ```bash
   ansible all -m ping -K
   ansible-playbook playbook.yml --check --diff -K
   ```

5. Apply the configuration:

   ```bash
   ansible-playbook playbook.yml --diff -K
   ```

The playbook enables UFW after adding the SSH allow rule. Confirm the SSH source matches your VirtualBox NAT setup before applying, or you could lock yourself out of the VM. In this lab, VirtualBox's NAT gateway is `10.0.2.2`.
In check mode, Ansible skips starting or restarting the service and skips the health check because the unit file is only previewed and does not yet exist on the VM. During a normal run, Ansible applies any pending service changes, then requires `/health` to return HTTP 200 with `{"status":"ok"}`. A failed health check makes the playbook fail.

## Verify

Query the API from inside the guest via Ansible:

```bash
ansible linux_servers -m uri -a 'url=http://127.0.0.1:8080/health return_content=true' -K
```

Expected response:

```json
{"status":"ok"}
```

On the VM:

```bash
sudo systemctl status status-api
sudo journalctl -u status-api --since today
sudo ufw status verbose
```

If the playbook fails at the health check, inspect the service and its recent logs on the VM:

```bash
ansible linux_servers -m command -a 'systemctl status status-api.service --no-pager' -K
ansible linux_servers -m command -a 'journalctl -u status-api.service -n 50 --no-pager' -K
```

After fixing the cause, rerun the playbook. If the service is running but unresponsive, restart it with `ansible linux_servers -m ansible.builtin.systemd_service -a 'name=status-api.service state=restarted' -K`, then rerun the playbook to confirm the health check passes.

Run the playbook again. Ansible should report no changes when the host already matches the declared configuration. That is idempotency: repeating the desired-state operation does not keep changing a correctly configured host.

## Verified lab result

Applied to an Ubuntu Server 24.04.4 VM through VirtualBox NAT. The `status-api` systemd service was active, `/health` returned `{"status":"ok"}`, and UFW was active with default inbound deny and outbound allow. SSH was allowed from `10.0.2.2`; TCP/8080 was allowed by UFW but was not forwarded by VirtualBox. A second Ansible run completed with `changed=0` and `failed=0`.

## What this project demonstrates

- Inventory-based management of a remote Linux host.
- Variables, templates, handlers, and a reusable role.
- Safe service ownership and systemd hardening options.
- Explicit firewall policy and SSH source restriction.
- Idempotent configuration and check mode review.
- Health verification after service changes, with retry and log-based troubleshooting.
- GitHub Actions CI for Ansible syntax and lint checks without VM credentials.

## Scope and next steps

This is a single-VM learning lab, not a production baseline. It does not configure TLS, automatic OS patching, central logging, or multi-host rollout. Possible extensions are Ansible Vault for secrets, Molecule for role testing, and a reverse proxy with HTTPS after a domain is available.

The recorded result describes this local lab. Do not claim a deployment to another host until you have run the playbook and verified it there.
