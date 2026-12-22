# ansible-linux-platform

Ansible roles for the day-to-day operation of Enterprise Linux 9 servers: controlled patching, baseline hardening, user management and health checks.

## Why

Running a Linux fleet by hand leads to drift and risky maintenance windows. These roles make the common jobs repeatable, reviewable and safe to run in batches.

## What is included

| Playbook | Role | What it does | Changes hosts |
|---|---|---|---|
| `playbooks/healthcheck.yml` | `healthcheck` | Checks disk usage, memory and failed services | No |
| `playbooks/patch.yml` | `patching` | Applies updates in batches, with an optional reboot | Yes |
| `playbooks/users.yml` | `users` | Manages accounts, SSH keys and sudo rules | Yes |
| `playbooks/harden.yml` | `hardening` | Applies SSH and kernel network settings | Yes |

## Requirements

- Control node: ansible-core 2.15 or later
- Managed nodes: RHEL 9 or a compatible distribution (Rocky, AlmaLinux, Oracle Linux)
- An account on the managed nodes with SSH access and sudo rights

## Quick start

```bash
ansible-galaxy collection install -r requirements.yml
cp inventory/example.yml inventory/hosts.yml   # ignored by Git
# edit inventory/hosts.yml, then:

ansible-playbook -i inventory/hosts.yml playbooks/healthcheck.yml
ansible-playbook -i inventory/hosts.yml playbooks/harden.yml --check --diff
```

Use `--limit <host>` to try a change on one host first.

## Patching

```bash
# Security updates only, two hosts at a time, reboot if needed
ansible-playbook -i inventory/hosts.yml playbooks/patch.yml \
  -e patch_serial=2 -e '{"patching_security_only": true, "patching_reboot": true}'
```

The play stops if any host in a batch fails, so a bad update does not reach the whole fleet.

## Main variables

| Variable | Default | Purpose |
|---|---|---|
| `patch_serial` | `25%` | Batch size for patching |
| `patching_security_only` | `false` | Install security updates only |
| `patching_exclude` | `[]` | Packages to hold back |
| `patching_min_free_mb` | `1024` | Free space needed in `/var` |
| `patching_reboot` | `false` | Reboot when updates require it |
| `hardening_permit_root_login` | `prohibit-password` | SSH root login policy |
| `hardening_password_authentication` | `true` | Allow SSH passwords |
| `hardening_sysctl` | see role defaults | Kernel settings to apply |
| `users_accounts` | `[]` | Accounts to manage |
| `healthcheck_disk_max_percent` | `85` | Disk usage limit |
| `healthcheck_memory_min_mb` | `256` | Minimum available memory |

## User example

```yaml
users_accounts:
  - name: alice
    groups: [wheel]
    ssh_keys:
      - "{{ lookup('file', '~/.ssh/alice.pub') }}"
  - name: deploy
    sudo_nopasswd: true
  - name: former-user
    state: absent
```

The role does not set passwords. An account without a password can only use sudo when `sudo_nopasswd` is `true`.

## Safety notes

- Password logins stay enabled by default. Confirm that key-based access works before setting `hardening_password_authentication: false`.
- SSH and sudo files are validated before they are installed.
- Removing a user keeps the home directory.
- This is a practical baseline, not a full CIS or STIG implementation.

## License

MIT
