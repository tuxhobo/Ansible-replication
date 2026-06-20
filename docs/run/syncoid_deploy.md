# Run Book: syncoid_deploy.md

## Purpose

Deploy the syncoid replication service on a fresh Debian LXC container.
Establishes ZFS pool replication from lala110 to lala160 via a dedicated
point-to-point replication network.

Written for a future operator with no prior context.
Follow steps exactly and in order.

Errors are not expected at any step.
Any deviation is a stop condition.

---

## Scope

This run book covers:

- Manual LXC creation in Proxmox
- Manual bootstrap of ansible and admin users
- SSH key distribution to the LXC
- Replication network verification
- syncoid LXC deployment via Ansible
- Post-run validation

Intentionally stops before:
- ZFS dataset-level replication troubleshooting
- TrueNAS pool management

---

## Preconditions

- Control host configured per `configure_ansible.md`
- Vault password file exists at `~/.ansible/.vault_pass_replication`
- All four vault files encrypted and populated
- Proxmox hosts lala100 and lala150 are running
- TrueNAS VMs lala110 and lala160 are running
- Replication network is configured on Proxmox hosts (bond0, vmbr1)
- TrueNAS replication interfaces and static routes are configured

---

## Phase 1: Create the LXC Container

Create via the Proxmox UI on lala100.

**General:**
- CT ID: `107`
- Hostname: `syncoid100`
- Unprivileged: `yes`
- Nesting: `no`

**Template:**
- Storage: `local`
- Template: `Debian 12`

**Disks:**
- Storage: `local-lvm`
- Disk size: `20GB`

**CPU:**
- Cores: `4`

**Memory:**
- Memory: `1024 MiB`
- Swap: `1024 MiB`

**Network — eth0 (management):**
- Bridge: `vmbr0`
- IPv4: `10.0.0.107/24`
- Gateway: `10.0.0.1`

Do not configure eth1 (replication interface) here.
Ansible configures it.

Start the container after creation.

---

## Phase 2: Manual Bootstrap

Log in to the LXC console as root via the Proxmox UI.

### Step 1: System update

```bash
apt update && apt upgrade -y
```

### Step 2: Install sudo

```bash
apt install sudo -y
```

### Step 3: Add admin user

```bash
adduser admin
usermod -aG sudo admin
```

### Step 4: Add ansible user

```bash
adduser ansible --disabled-password --gecos ""
usermod -aG sudo ansible
```

### Step 5: Configure passwordless sudo for ansible user

```bash
echo "ansible ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/ansible
chmod 440 /etc/sudoers.d/ansible
```

### Step 6: Create .ssh directory for ansible user

```bash
mkdir -p /home/ansible/.ssh
chmod 700 /home/ansible/.ssh
chown ansible:ansible /home/ansible/.ssh
```

### Step 7: Set timezone

```bash
timedatectl set-timezone America/New_York
timedatectl status
```

Confirm `Time zone: America/New_York` in output before continuing.

---

## Phase 3: SSH Key Distribution

Run from the Ansible control host.

### Step 1: Copy key to LXC

```bash
ssh-copy-id -i ~/.ssh/ansible_replication_key.pub ansible@10.0.0.107
```

### Step 2: Verify Ansible connectivity

```bash
ansible lala107 -m ping
```

Expected:

```
lala107 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

Any other result is a stop condition.

---

## Phase 4: Verify Replication Network

Confirms the replication network is correctly configured before touching syncoid.

```bash
ansible-playbook playbooks/verify.yml
```

Expected: all tasks `ok`. No `DRIFT DETECTED`, `MISSING`, or `UNREACHABLE`.

Any failure is a stop condition. Resolve before proceeding.

---

## Phase 5: Deploy syncoid

### Step 1: Run the syncoid playbook

```bash
ansible-playbook playbooks/syncoid.yml
```

Expected: all tasks `ok` or `changed`. No failures.

### Step 2: Install replicator SSH key on TrueNAS hosts

If the replicator key was newly generated, the playbook prints it:

```
TASK [syncoid_install : Display public key...]
ok: [lala107] => {
    "msg": "Replicator public key: ssh-ed25519 AAAA..."
}
```

Add this key to the replicator user on both TrueNAS hosts.
TrueNAS does not expose `authorized_keys` via the API — use the TrueNAS shell.

**On lala110 and lala160:**

```bash
su - replicator
mkdir -p ~/.ssh && chmod 700 ~/.ssh
echo "ssh-ed25519 AAAA..." >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

### Step 3: Test SSH connectivity from syncoid LXC

Log in to lala107 and run:

```bash
ssh -i /home/replicator/.ssh/id_ed25519 replicator@172.16.100.2 'zfs list atl'
ssh -i /home/replicator/.ssh/id_ed25519 replicator@172.16.150.2 'zfs list atl'
```

Both must succeed. Any failure is a stop condition.

---

## Phase 6: Validate

### Step 1: Verify timer is scheduled

```bash
systemctl list-timers --all | grep syncoid
```

Expected: timer active, next trigger at 01:00.

### Step 2: Run consistency check

```bash
ansible-playbook playbooks/verify.yml
```

Expected: all tasks `ok`, no drift.

### Step 3: Check first timer run

After 01:00 the following morning:

```bash
journalctl -u syncoid-atl.service --since "today"
```

Expected: service ran, exit code 0, 1, or 2.
Exit code 3 is a CRITICAL error. Investigate before the next run.

---

## Stop Point

At this stage:
- LXC container is running with management network configured
- Replication network interface (eth1) configured and verified
- syncoid binary installed and version-pinned
- replicator user exists with SSH key on both TrueNAS hosts
- systemd timer active and scheduled daily at 01:00

---

## Notes

- Manual bootstrap steps are intentional — do not automate without updating this document
- Update when Ansible syntax, Debian version, or syncoid install method changes
- The replicator SSH key is stored at `/home/replicator/.ssh/id_ed25519` on lala107
