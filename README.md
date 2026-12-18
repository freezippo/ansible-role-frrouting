# frrouting

[![CI](https://github.com/freezippo/ansible-role-frrouting/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/freezippo/ansible-role-frrouting/actions/workflows/build.yml)

Installs FRRouting from the FRR package repositories and renders its integrated configuration:
BGP and static routes from raw lines, OSPF from a structured definition or raw lines, VLAN
interfaces on Debian, with input checks and configuration backups. Its main use next to the
`strongswan` role is BGP over the tunnels of an AWS Site-to-Site VPN.

The role never applies a configuration that `vtysh -C` rejects, never upgrades FRR unless asked
to, and never touches network configuration other than the VLAN interfaces it is given.

Based on [openstack/ansible-role-frrouting](https://opendev.org/openstack/ansible-role-frrouting)
from OpenDev, originally created by VEXXHOST, Inc. and maintained by the OpenStack-Ansible
project. This fork builds on it with fixes, broader platform support and its own tests; it is not
affiliated with OpenStack.

## Requirements

- Target: Debian 12 or 13, Ubuntu 22.04 or 24.04, Enterprise Linux 9 or 10 on x86_64 (FRR
  publishes no EL packages for other architectures), with systemd. Root on the target
  (`become: true` or `ansible_user: root`).
- Controller: ansible-core 2.21 or newer, the collections from `requirements.yml`
  (`ansible.utils` for the address checks, `community.general` for `modprobe`), and the
  `netaddr` Python library, which the address checks use:

  ```sh
  ansible-galaxy collection install -r requirements.yml
  pip install netaddr
  ```

## Usage

`requirements.yml` of the playbook repository:

```yaml
roles:
  - name: freezippo.frrouting
    src: https://github.com/freezippo/ansible-role-frrouting.git
    scm: git
    version: master
```

```yaml
- hosts: vpn_gateways
  become: true
  roles:
    - role: freezippo.frrouting
      tags: [frrouting]
```

## What the role does

1. `tasks/main.yml` loads the repositories and packages of the OS family
   (`vars/<family>.yml`).
2. `tasks/preflight.yml` checks the inputs (below) and reports renamed variables still in use.
3. `tasks/vlans.yml`, only when `frrouting_vlans` is set: installs `vlan`, `ifupdown` and `kmod`,
   loads `8021q` now and at boot, writes the interfaces into `/etc/network/interfaces.d` and
   cycles the ones that changed.
4. `tasks/install.yml` adds the FRR repository (`install_apt.yml`: deb822, `install_dnf.yml`: a
   `.repo` file with the signing key) and installs `frr` and `frr-pythontools`.
5. `tasks/configure.yml` enables the configured daemons in `/etc/frr/daemons` (a change
   restarts FRR), backs up `frr.conf` when it is about to change (`backup.yml`), enables the
   integrated configuration and writes `frr.conf`, checked with `vtysh -C` first.

A configuration change reloads FRR with `frr-reload.py` and waits for `vtysh` to answer
(`reload.yml`); when the reload fails, FRR is restarted instead. A package or daemon change
restarts it (`restart.yml`).

### Safety checks

Preflight stops the run, naming the variable and its value, when:

- `frrouting_bgpd_config`, `frrouting_staticd_routes` or `frrouting_ospfd_config` is not a list;
- `frrouting_ospf` is not a dictionary, its process id is outside 1 to 65535, its router id is
  not an IPv4 address, or a network is not CIDR with an area;
- `frrouting_package_state` or `frrouting_profile` has an unknown value;
- `frrouting_vlans` is set on anything but Debian, an entry lacks `vlan-raw-device` or a VLAN id
  from 1 to 4094, or a VLAN is declared twice;
- the host is EL on an architecture other than x86_64;
- `frrouting_backup_retain` is not a whole number.

### What the role never does

- apply a configuration that fails `vtysh -C`: the file is checked before it replaces the
  current one, so the running configuration stays as it was
- upgrade FRR on its own (`frrouting_package_state: present`)
- replay `frr.conf` on top of a running FRR after a restart, which would duplicate list entries
- create VLAN interfaces on Ubuntu, where netplan owns the network

## Variables

The defaults, each with a comment, are in `defaults/main.yml`.

| Variable | Default | Description |
|---|---|---|
| `frrouting_bgpd_config` | `[]` | Raw BGP configuration lines |
| `frrouting_staticd_routes` | `[]` | Raw static route lines |
| `frrouting_ospf` | disabled | Structured OSPF configuration, keys below |
| `frrouting_ospfd_config` | `[]` | Raw OSPF configuration lines |
| `frrouting_bgpd_enable`, `frrouting_staticd_enable`, `frrouting_ospfd_enable` | derived | Daemon on when its configuration is set |
| `frrouting_daemons` | the three above | Daemon to flag, written to `/etc/frr/daemons` |
| `frrouting_profile` | `traditional` | `traditional` or `datacenter` |
| `frrouting_integrated_config_path` | `/etc/frr/frr.conf` | Integrated configuration file |
| `frrouting_package_state` | `present` | `latest` upgrades and restarts FRR when a new package is published |
| `frrouting_repos`, `frrouting_repos_keys`, `frrouting_distro_packages` | per OS family | FRR repositories, keys and packages |
| `frrouting_vlans` | `[]` | VLAN interfaces, Debian only, keys below |
| `frrouting_backup_config` | `true` | Back up `frr.conf` before it changes |
| `frrouting_backup_dir` | `/var/backups/frr` | Where the copies go |
| `frrouting_backup_retain` | `5` | Copies to keep |

### `frrouting_ospf` keys

| Key | Required | Description |
|---|---|---|
| `enabled` | yes | Render the OSPF section |
| `router_id` | no | IPv4 address; empty: the host's default IPv4 address |
| `process_id` | no | 1 to 65535 |
| `networks` | no | `[{network: 10.51.0.0/24, area: 0.0.0.0}]` |
| `passive_interfaces` | no | Interface names |
| `redistribute` | no | `[{protocol: bgp, route_map: bgp-to-ospf}]`, `route_map` optional |
| `areas` | no | `[{id: 0.0.0.1, type: stub, no_summary: false}]`, `type` stub or nssa |
| `reference_bandwidth` | no | Mbps, for the cost calculation |
| `log_adjacency_changes` | no | Log neighbour state changes |
| `default_information`, `default_information_always`, `default_information_metric` | no | Originate a default route |

### `frrouting_vlans` items

| Key | Required | Description |
|---|---|---|
| `vlan-raw-device` | yes | Parent interface, e.g. `eno1` |
| `id` | yes | VLAN id, 1 to 4094 |
| any other key | no | Written as `<key> <value>` into the `iface` stanza: `address`, `netmask`, `gateway`, `mtu`, `up`, `down` |

### Renamed variables

Every variable used to be named `frr_*`, as in the OpenDev role. The old names still work, print
a deprecation notice, and will be removed in the next major release: `frr_bgpd_config` is now
`frrouting_bgpd_config`, and so on for all of them.

## Example: BGP with AWS over two VPN tunnels

The tunnels themselves come from the `strongswan` role, bound to `xfrm1` and `xfrm2`; the inside
addresses of each tunnel are on those interfaces. AWS speaks BGP as ASN 64512 on the `.1` of each
inside /30, the customer gateway is the `.2`.

```yaml
- hosts: vpn_gateway
  become: true
  roles:
    - role: freezippo.frrouting
      vars:
        frrouting_bgpd_config:
          - "router bgp 65000"
          - " bgp router-id 169.254.10.2"
          - " neighbor AWS peer-group"
          - " neighbor AWS remote-as 64512"
          - " neighbor AWS timers 10 30"
          - " neighbor 169.254.10.1 peer-group AWS"
          - " neighbor 169.254.20.1 peer-group AWS"
          - " address-family ipv4 unicast"
          - "  network 10.20.0.0/16"
          - "  neighbor AWS route-map AWS-IN in"
          - "  neighbor AWS route-map AWS-OUT out"
          - " exit-address-family"
          - "route-map AWS-IN permit 10"
          - "route-map AWS-OUT permit 10"
```

`timers 10 30` are the keepalive and hold time AWS uses. The route maps are where the
filtering goes; FRR's default `bgp ebgp-requires-policy` drops everything without them.

## Check mode

`--check --diff` shows the drift of `frr.conf`, the daemons and the VLAN files on a host with FRR
installed. On a host without FRR it shows the repository and package installation and skips the
rest, which acts on `/etc/frr` and `vtysh`; those appear on the next check after a real run.
Interfaces are not cycled in check mode.

## Tests

Molecule with the Docker driver, on
[freezippo/ansible-images](https://hub.docker.com/r/freezippo/ansible-images)
(`MOLECULE_IMAGE`: `debian12`, `debian13`, `ubuntu-2204`, `ubuntu-2404`, `centos9`, `centos10`).
Every scenario runs converge, idempotence and verify.

| Scenario | Covers |
|---|---|
| `default` | Two routers, eBGP session and static routes |
| `os-matrix` | One router with BGP, VLAN interfaces on Debian; set through the old `frr_*` names |
| `ospf` | Three routers in three areas, a stub area |
| `multi-protocol` | BGP at the edge redistributed into OSPF, default route reaching the inside |
| `upgrade` | The configuration evolves in five steps, each checked for idempotence and a backup |
| `validation` | Invalid input is rejected with a useful message; a configuration that fails `vtysh -C` leaves the running one untouched |

```sh
pip install 'ansible-core>=2.21' molecule 'molecule-plugins[docker]' docker netaddr
molecule test -s default                         # debian13
MOLECULE_IMAGE=ubuntu-2404 molecule test -s ospf
```

The EL images only work on x86_64 hosts, so on Apple Silicon they run in CI only. GitHub Actions
runs `os-matrix` on all six images and every other scenario on one of them for pull requests and
pushes (11 jobs); the weekly schedule and a manual run (`workflow_dispatch`) take the full matrix
of 36.

Check mode was run by hand with `molecule converge -- --check --diff` on a fresh and on a
converged container.

## Not verified

- BGP with a real AWS Site-to-Site VPN; the tests peer FRR with FRR.
- EL locally; EL runs in CI only (x86_64).

## Design notes

- **Why raw BGP lines and not a structured definition.** BGP setups differ too much (peer
  groups, route maps, address families) for a schema to be shorter than the configuration it
  produces; `vtysh -C` checks the result.
- **Why the role keeps its own backups instead of `backup: true`.** It keeps a fixed number of
  timestamped copies in one directory and removes the older ones.

## License

Apache 2.0, see `LICENSE`.
