# Bootstrap role

Creates an admin account on a fresh host so later playbooks can connect with SSH.
The role is run through [`playbooks/bootstrap.yml`](../../playbooks/bootstrap.yml) as the `bootstrap_user`.

## Configuration

Set these variables in `inventory/group_vars/vps/main.yml`:

- `bootstrap_user`: SSH user used by the bootstrap playbook, normally `root`
- `admin_user`: account created on each host

Store `admin_ssh_public_key` and `admin_password` in Ansible Vault.
The role stops if `admin_ssh_public_key` is missing or empty.

## What it changes

- Installs `sudo`, `zsh`, and `git`
- Creates the `wheel` group and admin account
- Sets the admin account shell to `/usr/bin/zsh`
- Replaces the account's authorized keys with `admin_ssh_public_key`
- Grants passwordless sudo through a validated sudoers drop-in
- Sets the host name to its Ansible inventory name

## Requirements

Install the required collection:

```sh
ansible-galaxy collection install ansible.posix
```

## Usage

```sh
# Configure every host in the vps inventory group
ansible-playbook playbooks/bootstrap.yml

# Configure one host
ansible-playbook playbooks/bootstrap.yml --limit node1
```

> **Warning:** The role replaces all existing authorized keys for `admin_user` and grants
> passwordless sudo. Verify the public key and host inventory before running it.
