# Run Book: configure_ansible.md

## Purpose

Install and configure Ansible on the control host.
One-time setup. Once complete, the control host is ready to run all project playbooks.

Written for a future operator with no prior context.
Follow steps exactly and in order.

Errors are not expected at any step.
Any deviation is a stop condition.

---

## Scope

This run book covers:

- WSL2 and Ubuntu setup on Windows 11
- Ansible installation
- Project clone and structure verification
- ansible.cfg configuration
- Inventory validation
- Collections installation
- Vault setup
- SSH key generation

Intentionally stops before:
- LXC container creation (covered in `syncoid_deploy.md`)
- Replication network verification (covered in `syncoid_deploy.md`)
- syncoid deployment (covered in `syncoid_deploy.md`)

---

## Preconditions

- Windows 11 with internet access
- Homelab intranet access (10.0.0.0/24 reachable)

---

## Step 1: Install WSL2 and Ubuntu

From PowerShell running as Administrator:

```powershell
wsl --install -d Ubuntu-22.04
```

Reboot when prompted. Set a username and password when the Ubuntu terminal opens.

All remaining steps run inside the WSL2 Ubuntu shell.

---

## Step 2: Install Ansible

```bash
sudo apt update && sudo apt install -y ansible
```

Verify:

```bash
ansible --version
```

Expected (versions may differ):

```
ansible [core 2.17.x]
  config file = /home/<user>/home-lab/ansible-replication/ansible.cfg
  python version = 3.10.x
```

---

## Step 3: Clone the Project

```bash
git clone https://github.com/tuxhobo/ansible-replication ~/home-lab/ansible-replication
cd ~/home-lab/ansible-replication
```

All subsequent steps assume the working directory is `~/home-lab/ansible-replication`.

---

## Step 4: Verify ansible.cfg

Confirm `ansible.cfg` in the project root contains:

```ini
# ansible.cfg
[defaults]
inventory           = inventories/hosts.yml
roles_path          = roles
collections_path     = ~/.ansible/collections:/usr/share/ansible/collections:/usr/lib/python3/dist-packages/ansible_collections
vault_password_file = ~/.ansible/.vault_pass_replication
log_path             = /tmp/ansible.log

[ssh_connection]
#pipelining = true
```
The collections_path specifies user level collections.

Check the ./collections.requirements.yml
```imi
collections:
  - name: community.general
    version: ">=9.0.0"
  - name: community.proxmox
    version: ">=1.5.0"
  - name: ansible.posix
    version: ">=1.5.0"
  - name: ansible.utils
    version: ">=4.1.0"
```


---

## Step 5: Verify Inventory Graph

```bash
ansible-inventory --graph
```

Expected:

```
@all:
  |--@ungrouped:
  |--@proxmox_hosts:
  |  |--lala100
  |  |--lala150
  |--@truenas_hosts:
  |  |--lala110
  |  |--lala160
  |--@syncoid_hosts:
  |  |--syncoid100
  |--@site_primary:
  |  |--lala100
  |  |--lala110
  |  |--syncoid100
  |--@site_secondary:
  |  |--lala150
  |  |--lala160
```

Any YAML errors or missing hosts are a stop condition.

---

## Step 6: Install Collections

```bash
ansible-galaxy collection install -r collections/requirements.yml
```

Verify:

```bash
ansible-galaxy collection list | grep -E "community\.(general|proxmox)|ansible\.posix"
```

All three must be present.

---

## Step 7: Configure Vault

Create the vault password file:

```bash
mkdir -p ~/.ansible
echo "your-vault-password" > ~/.ansible/.vault_pass_replication
chmod 600 ~/.ansible/.vault_pass_replication
```

Populate and encrypt each vault file:

```bash
ansible-vault edit inventories/host_vars/lala100/vault.yml
ansible-vault edit inventories/host_vars/lala150/vault.yml
ansible-vault edit inventories/host_vars/lala110/vault.yml
ansible-vault edit inventories/host_vars/lala160/vault.yml
```

Each file contains one variable:

| File | Variable |
|---|---|
| lala100/vault.yml | `vault_pve_api_token` |
| lala150/vault.yml | `vault_pve_api_token` |
| lala110/vault.yml | `truenas_api_key` |
| lala160/vault.yml | `truenas_api_key` |

Retrieve values from the respective UIs:
- Proxmox: Datacenter → Permissions → API Tokens → `ansible@pam!automation`
- TrueNAS: Credentials → API Keys

---

## Step 8: Generate Ansible SSH Key

```bash
ssh-keygen -t ed25519 -C "ansible_replication" -f ~/.ssh/ansible_replication_key
```

Do not set a passphrase. Ansible requires unattended key-based auth.

Confirm:

```bash
ls -la ~/.ssh/ansible_replication_key*
```

Expected:
```
~/.ssh/ansible_replication_key
~/.ssh/ansible_replication_key.pub
```

Key distribution to the syncoid LXC is covered in `syncoid_deploy.md`.

---

## Stop Point

At this stage:
- Ansible is installed and configured
- Inventory is validated
- Collections are installed
- Vault is initialised and populated
- SSH key is generated

Proceed to `syncoid_deploy.md`.

---

## Notes

- This run book covers control host setup only
- Update when Ansible version, WSL distribution, or project structure changes
