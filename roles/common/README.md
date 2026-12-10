# Common role

Applies baseline system, firewall, and shell configuration to managed VPS hosts.
The role is run through [`playbooks/base.yml`](../../playbooks/base.yml) for the `vps` group.

## Configuration

Set these variables in `inventory/group_vars/all/main.yml` (`admin_user`) and `inventory/group_vars/vps/main.yml`:

- `admin_user`: account whose Oh My Zsh setup is configured
- `public_tcp_ports`: TCP ports to allow through `firewalld`; defaults to an empty list
- `ohmyzsh_theme`: Oh My Zsh theme; defaults to `robbyrussell`
- `ohmyzsh_plugins`: Oh My Zsh plugins; defaults to `git`

## What it changes

- Sets `vm.max_map_count` to `262144` for Elasticsearch
- Installs `curl`, `unzip`, `git`, `firewalld`, and `vim`
- Enables and starts `firewalld`
- Opens the configured TCP ports permanently and immediately
- Clones Oh My Zsh into the admin user's home and manages its configuration block in `.zshrc`

## Requirements

Install the required collection:

```sh
ansible-galaxy collection install ansible.posix
```

The `admin_user` account must already exist. The bootstrap role creates it and installs
`zsh`.

## Usage

```sh
# Configure every host in the vps inventory group
ansible-playbook playbooks/base.yml

# Configure one host
ansible-playbook playbooks/base.yml --limit node1
```
