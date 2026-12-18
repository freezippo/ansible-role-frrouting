# os-matrix scenario

A single router, used as a quick check that the role installs and configures
FRR on a given distribution:

- BGP with one (unreachable) neighbor: bgpd running, configuration applied,
  `vtysh -C` accepts the file, a backup was taken.
- On Debian, a VLAN interface (`eth0.100`) created through ifupdown, with
  `8021q` set up to load at boot.

The distribution comes from `MOLECULE_IMAGE`, a tag of
`freezippo/ansible-images`; CI runs the scenario on every image.

```bash
MOLECULE_IMAGE=debian12 molecule test -s os-matrix
```

The EL images (`centos9`, `centos10`) only work on x86_64 hosts: FRR does not
publish EL packages for other architectures.
