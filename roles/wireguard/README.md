# WireGuard role

Builds an idempotent full-mesh WireGuard network between nodes over their public IPs so cluster services (such as Elasticsearch transport) can communicate over private encrypted tunnel addresses.
The role is run through [`playbooks/network.yml`](../../playbooks/network.yml) for the `wireguard_mesh` group.

## Configuration

Set group-level variables in `inventory/group_vars/wireguard_mesh/main.yml`:

- `wg_subnet_cidr`: private subnet CIDR for the mesh (for example, `10.10.0.0/24`)
- `wg_port`: UDP listen port for WireGuard (for example, `51820`)
- `wg_interface`: interface name used for `/etc/wireguard/<name>.conf` and `wg-quick@<name>` (for example, `wg0`)
- `wg_extra_peers`: optional list of external peers (such as an admin workstation), each with `name`, `public_key`, and `allowed_ips`

Set per-host variables in `inventory/host_vars/<host>.yml`:

- `wg_ip`: this host's static IP inside `wg_subnet_cidr` (for example, `10.10.0.1`)
- `wg_public_endpoint`: this host's public IP or hostname that peers connect to

## What it changes

- Installs `wireguard-tools`
- Generates `/etc/wireguard/privatekey` (`umask 077`) and derives `/etc/wireguard/publickey` once per host
- Reads each host's keys into facts so peers can exchange public keys via `hostvars` (keeping private keys local)
- Opens `{{ wg_port }}/udp` permanently and immediately in `firewalld`
- Renders `/etc/wireguard/{{ wg_interface }}.conf` (`0400`, `root:root`) with every other host in `wireguard_mesh` plus any `wg_extra_peers`
- Enables and starts `wg-quick@{{ wg_interface }}`
- Performs a rolling restart (`throttle: 1`) when the config changes so cluster quorum is preserved, flushing handlers before verification
- Verifies tunnel connectivity by pinging every other peer's `wg_ip`

## Requirements

Install the required collection:

```sh
ansible-galaxy collection install ansible.posix
```

- Hosts must have `firewalld` running (configured by the `common` role) and Linux kernel WireGuard support (built into Rocky Linux 10).
- Every host in `wireguard_mesh` must be included in the play run so its `wireguard_public_key` fact is populated in `hostvars`.

## Usage

```sh
# Configure the full WireGuard mesh
ansible-playbook playbooks/network.yml
```

> **Warning:** Do not run this role with `--limit <single-host>`. The template reads `wireguard_public_key` from `hostvars` for every host in `wireguard_mesh`, so limiting the play to a subset of nodes will fail with undefined peer keys.
