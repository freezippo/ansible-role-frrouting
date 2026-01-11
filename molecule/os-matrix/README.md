# OS Platform Matrix Test Scenario

## Purpose

This Molecule scenario tests the `ansible-role-frrouting` across multiple operating systems to ensure cross-platform compatibility.

## Tested Platforms

Currently tested platforms:
- **Debian Bookworm** (Debian 12) - Debian family
- **Ubuntu 24.04** (Noble Numbat) - Debian family

### Rocky Linux Support

Rocky Linux 9 (RedHat family) is supported but requires **x86_64 architecture** due to FRR package availability limitations.

**To enable Rocky Linux testing:**
1. Ensure you're running on an x86_64 system
2. Uncomment the Rocky Linux platform in `molecule.yml`
3. Run the test

**Note:** ARM64 systems (including Apple Silicon Macs) cannot test Rocky Linux due to FRR package architecture constraints.

## What This Scenario Tests

For each platform, the scenario verifies:

✓ FRR service installs and runs correctly
✓ BGP daemon is operational
✓ Configuration is applied correctly
✓ Config syntax validation works
✓ Backup system is functional

## Running the Test

### Quick Test (Create, Converge, Verify)
```bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule test -s os-matrix
```

### Development Workflow
```bash
# Create containers
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule create -s os-matrix

# Apply role
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule converge -s os-matrix

# Verify
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule verify -s os-matrix

# Cleanup
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule destroy -s os-matrix
```

## Test Configuration

The scenario uses a simple BGP configuration to verify basic functionality across all platforms:
- BGP AS: 65000
- Router ID: 10.0.0.1
- Neighbor: 10.0.1.1 (AS 65001)

This minimal configuration ensures the role can:
- Install FRR packages
- Configure daemons
- Generate valid configurations
- Manage backups

## Architecture Notes

The role uses OS family-specific variables:
- **Debian family** (Debian, Ubuntu): Uses `vars/debian.yml`
  - Package manager: APT
  - Repository: FRR Debian repository

- **RedHat family** (Rocky, CentOS, RHEL): Uses `vars/redhat.yml`
  - Package manager: DNF/YUM
  - Repository: FRR RPM repository

## Limitations

1. **Architecture**: RedHat family testing requires x86_64
2. **Networking**: Tests don't verify actual BGP peering (no real neighbors)
3. **Scope**: Tests basic functionality, not advanced features

## Success Criteria

All platforms must:
- Install FRR successfully
- Start FRR service
- Apply BGP configuration
- Pass config syntax validation
- Create configuration backups

## Troubleshooting

### Rocky Linux fails with architecture error
This is expected on ARM64 systems. Either:
- Test on x86_64 system
- Keep Rocky Linux commented out in molecule.yml

### Container fails to start
Ensure:
- Docker is running
- DOCKER_HOST environment variable is set correctly
- Container images are accessible

### FRR service fails to start
Check:
- systemd is working in container (privileged mode required)
- FRR packages installed successfully
- No port conflicts
