# Validation Scenario Design

**Date:** 2026-01-05
**Phase:** 3.2 - Validation Scenario
**Status:** Design Complete

## Overview

This design document describes a comprehensive validation testing scenario that verifies our error handling framework protects production systems from invalid configurations. The scenario tests validation at all three layers (Ansible, FRR syntax, runtime) and proves the system preserves state when validation fails.

## Objectives

1. **Multi-Layer Validation:** Verify validation catches errors at Ansible, FRR syntax, and runtime layers
2. **Clear Error Messages:** Ensure error messages are actionable and guide users to fixes
3. **Safe Failure Modes:** Prove system state preserved when validation fails (no partial changes)
4. **Recovery Testing:** Test backup and recovery mechanisms work correctly after failures

## Test Architecture

### Two-Phase Testing Model

**Phase 1: Input Validation Tests (`validate_input.yml`)**
- Runs on `localhost` without containers
- Tests `tasks/validate_config.yml` logic catches bad variable inputs
- Uses `import_role` with `block`/`rescue` to catch expected failures
- Validates error messages are helpful and specific
- Runtime: ~10-15 seconds

**Phase 2: Deployment Validation Tests (`validate_deployment.yml`)**
- Single Debian container for realistic FRR environment
- Tests FRR syntax validation (`vtysh -C -f`) catches malformed configs
- Tests complete failure→backup→recovery cycle
- Verifies system state preservation on failure
- Runtime: ~3-4 minutes

**Total estimated runtime:** 4-5 minutes

### File Structure

```
molecule/validation/
├── molecule.yml              # Single debian:bookworm platform
├── prepare.yml               # Install FRR packages
├── converge.yml              # Deploy baseline valid config
├── validate_input.yml        # Phase 1: Ansible validation tests
├── validate_deployment.yml   # Phase 2: FRR syntax/runtime tests
└── verify.yml                # Verify recovery and final state
```

### Execution Flow

1. **prepare.yml** - Install FRR on test container
2. **converge.yml** - Deploy known-good baseline config
3. **validate_input.yml** - Test Ansible-level validation (fast)
4. **validate_deployment.yml** - Test FRR validation + recovery
5. **verify.yml** - Confirm system in clean, working state

## Test Cases by Layer

### Layer 1: Ansible Variable Validation

Tests our `tasks/validate_config.yml` catches invalid inputs before deployment.

**Test Cases:**

1. **BGP config wrong type**
   - Input: `frr_bgpd_config: "string"` (should be list)
   - Expected: "must be a list of configuration strings"

2. **Invalid static route format**
   - Input: `frr_staticd_routes: {dict: value}` (should be list)
   - Expected: "must be a list of route strings"

3. **OSPF config wrong type**
   - Input: `frr_ospf: ["list"]` (should be dict)
   - Expected: "must be a dictionary/mapping"

4. **Invalid OSPF router-id**
   - Input: `frr_ospf.router_id: "not-an-ip"`
   - Expected: "must be valid IPv4 address"

5. **Bad CIDR notation**
   - Input: `frr_ospf.networks: [{network: "10.0.0.0"}]` (missing /prefix)
   - Expected: "must be valid CIDR notation"

6. **OSPF process ID out of range**
   - Input: `frr_ospf.process_id: 99999`
   - Expected: "must be between 1-65535"

### Layer 2: FRR Syntax Validation

Tests template validation via `vtysh -C -f` catches syntax errors.

**Test Cases:**

7. **BGP syntax error**
   - Input: `"routr bgp 65000"` (typo in command)
   - Expected: vtysh validation fails, config not deployed

8. **Invalid OSPF command**
   - Input: Malformed network statement
   - Expected: vtysh validation fails, config not deployed

### Layer 3: Runtime Validation

Tests daemon health checks catch runtime issues.

**Test Cases:**

9. **Configuration conflict**
   - Input: Enable bgpd without providing frr_bgpd_config
   - Expected: Deployment completes but validation may catch empty config

## Recovery and Rollback Testing

### Baseline Setup

1. Deploy valid BGP + OSPF configuration
2. Verify daemons running and config applied
3. Confirm backup file created with timestamp

### Failure Simulation Cycle

**Test 1: Ansible Validation Failure (Safe Fail)**

1. Apply config with invalid OSPF router-id
2. Assert: Validation fails before deployment
3. Verify: No config file changes (mtime unchanged)
4. Verify: Daemons still running with original config
5. Verify: Backup file still intact

**Test 2: FRR Syntax Validation Failure (Safe Fail)**

1. Apply config with syntax error in BGP commands
2. Assert: Template validation fails (vtysh -C -f returns error)
3. Verify: Config file not deployed (old config still active)
4. Verify: Daemons not restarted (uptime unchanged)
5. Verify: Backup preserved from baseline deployment

**Test 3: Recovery After Failure**

1. Fix the invalid configuration (correct syntax)
2. Re-apply role with valid config
3. Verify: New config deployed successfully
4. Verify: Daemons restarted and healthy
5. Verify: New backup created with later timestamp
6. Verify: Idempotence (second run shows changed=0)

### State Preservation Assertions

- `/etc/frr/frr.conf` mtime unchanged after validation failures
- Daemon PIDs unchanged after validation failures
- Backup directory contains only successful deployment backups
- No partial or corrupted configurations present

## Implementation Details

### molecule.yml Configuration

```yaml
---
dependency:
  name: galaxy

driver:
  name: docker

platforms:
  - name: validator
    image: debian:bookworm
    pre_build_image: true
    privileged: true
    command: /sbin/init
    tmpfs:
      - /run
      - /tmp
    volumes:
      - /sys/fs/cgroup:/sys/fs/cgroup:ro

provisioner:
  name: ansible
  inventory:
    host_vars:
      validator:
        # Baseline valid configuration
        frr_bgpd_enable: true
        frr_bgpd_config:
          - "router bgp 65001"
          - " bgp router-id 10.0.0.1"
          - " neighbor 10.0.1.1 remote-as 65000"
        frr_ospf:
          enabled: true
          router_id: 10.0.0.1
          networks:
            - network: 10.0.0.0/24
              area: 0.0.0.0

verifier:
  name: ansible
```

### converge.yml - Baseline Deployment

```yaml
---
- name: Deploy baseline valid configuration
  hosts: validator
  roles:
    - role: ansible-role-frrouting
```

### validate_input.yml - Phase 1 Tests

```yaml
---
- name: Phase 1 - Ansible Variable Validation Tests
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Test BGP config wrong type (string instead of list)
      block:
        - import_role:
            name: ansible-role-frrouting
            tasks_from: validate_config.yml
          vars:
            frr_bgpd_enable: true
            frr_bgpd_config: "this should be a list"
        - fail:
            msg: "Validation should have failed but didn't"
      rescue:
        - assert:
            that:
              - "'must be a list' in ansible_failed_result.msg"
            fail_msg: "Error message not helpful: {{ ansible_failed_result.msg }}"

    - name: Test static routes wrong type (dict instead of list)
      block:
        - import_role:
            name: ansible-role-frrouting
            tasks_from: validate_config.yml
          vars:
            frr_staticd_routes:
              invalid: "should be list"
        - fail:
            msg: "Validation should have failed but didn't"
      rescue:
        - assert:
            that:
              - "'must be a list' in ansible_failed_result.msg"
            fail_msg: "Error message not helpful"

    - name: Test OSPF config wrong type (list instead of dict)
      block:
        - import_role:
            name: ansible-role-frrouting
            tasks_from: validate_config.yml
          vars:
            frr_ospf:
              enabled: true
              - "this should be dict"
        - fail:
            msg: "Validation should have failed but didn't"
      rescue:
        - assert:
            that:
              - "'must be a dictionary' in ansible_failed_result.msg"
            fail_msg: "Error message not helpful"

    - name: Test invalid OSPF router-id
      block:
        - import_role:
            name: ansible-role-frrouting
            tasks_from: validate_config.yml
          vars:
            frr_ospf:
              enabled: true
              router_id: "not-an-ip-address"
        - fail:
            msg: "Validation should have failed but didn't"
      rescue:
        - assert:
            that:
              - "'must be valid IPv4' in ansible_failed_result.msg"
            fail_msg: "Error message not helpful"

    - name: Test invalid OSPF network CIDR
      block:
        - import_role:
            name: ansible-role-frrouting
            tasks_from: validate_config.yml
          vars:
            frr_ospf:
              enabled: true
              networks:
                - network: "10.0.0.0"
                  area: 0.0.0.0
        - fail:
            msg: "Validation should have failed but didn't"
      rescue:
        - assert:
            that:
              - "'must be valid CIDR' in ansible_failed_result.msg"
            fail_msg: "Error message not helpful"

    - name: Test OSPF process_id out of range
      block:
        - import_role:
            name: ansible-role-frrouting
            tasks_from: validate_config.yml
          vars:
            frr_ospf:
              enabled: true
              process_id: 99999
        - fail:
            msg: "Validation should have failed but didn't"
      rescue:
        - assert:
            that:
              - "'must be between 1-65535' in ansible_failed_result.msg"
            fail_msg: "Error message not helpful"
```

### validate_deployment.yml - Phase 2 Tests

```yaml
---
- name: Phase 2 - FRR Syntax and Runtime Validation Tests
  hosts: validator
  tasks:
    # Capture baseline state
    - name: Get baseline config file stat
      stat:
        path: /etc/frr/frr.conf
      register: baseline_config_stat

    - name: Get baseline FRR service state
      systemd:
        name: frr
      register: baseline_service
      check_mode: true

    # Test 1: FRR syntax validation failure
    - name: Test BGP syntax error caught by vtysh validation
      block:
        - name: Apply config with syntax error
          import_role:
            name: ansible-role-frrouting
          vars:
            frr_bgpd_enable: true
            frr_bgpd_config:
              - "routr bgp 65001"  # Typo: should be "router"
              - " bgp router-id 10.0.0.1"
        - fail:
            msg: "Syntax validation should have failed"
      rescue:
        - name: Verify validation failed at template stage
          assert:
            that:
              - ansible_failed_result is defined
            fail_msg: "Expected template validation to fail"

        - name: Verify config file unchanged after syntax failure
          stat:
            path: /etc/frr/frr.conf
          register: after_syntax_error
          failed_when: after_syntax_error.stat.mtime != baseline_config_stat.stat.mtime

        - name: Verify FRR service still running
          systemd:
            name: frr
            state: started
          check_mode: true
          register: service_check
          failed_when: service_check.changed

    # Test 2: Recovery after failure
    - name: Apply valid config to recover
      import_role:
        name: ansible-role-frrouting
      vars:
        frr_bgpd_enable: true
        frr_bgpd_config:
          - "router bgp 65001"  # Fixed syntax
          - " bgp router-id 10.0.0.1"
          - " neighbor 10.0.1.1 remote-as 65000"
        frr_ospf:
          enabled: true
          router_id: 10.0.0.1
          networks:
            - network: 10.0.0.0/24
              area: 0.0.0.0

    - name: Verify recovery successful - config deployed
      stat:
        path: /etc/frr/frr.conf
      register: after_recovery
      failed_when: after_recovery.stat.mtime == baseline_config_stat.stat.mtime

    - name: Verify daemons healthy after recovery
      command: vtysh -c 'show daemons'
      register: daemons
      changed_when: false
      failed_when: "'bgpd' not in daemons.stdout or 'ospfd' not in daemons.stdout"

    # Test 3: Idempotence after recovery
    - name: Re-run role to test idempotence
      import_role:
        name: ansible-role-frrouting
      vars:
        frr_bgpd_enable: true
        frr_bgpd_config:
          - "router bgp 65001"
          - " bgp router-id 10.0.0.1"
          - " neighbor 10.0.1.1 remote-as 65000"
        frr_ospf:
          enabled: true
          router_id: 10.0.0.1
          networks:
            - network: 10.0.0.0/24
              area: 0.0.0.0
      register: idempotence_check

    - name: Verify idempotence (no changes on re-run)
      assert:
        that:
          - not idempotence_check.changed
        fail_msg: "Role should be idempotent after recovery"
```

### verify.yml - Final State Verification

```yaml
---
- name: Verify final system state after validation testing
  hosts: validator
  tasks:
    - name: Verify FRR configuration valid syntax
      command: vtysh -C -f /etc/frr/frr.conf
      changed_when: false

    - name: Check FRR service status
      systemd:
        name: frr
        state: started
      check_mode: true
      register: frr_status
      failed_when: frr_status.changed

    - name: Verify backup files exist
      find:
        paths: /var/backups/frr
        patterns: "frr.conf.*"
      register: backups
      failed_when: backups.matched == 0

    - name: Get latest backup
      shell: ls -t /var/backups/frr/frr.conf.* | head -1
      register: latest_backup
      changed_when: false

    - name: Verify latest backup is valid config
      command: vtysh -C -f {{ latest_backup.stdout }}
      changed_when: false

    - name: Verify daemons running
      command: vtysh -c 'show daemons'
      register: daemons
      changed_when: false
      failed_when: >
        'bgpd' not in daemons.stdout or
        'ospfd' not in daemons.stdout or
        'zebra' not in daemons.stdout

    - name: Verify BGP daemon operational
      command: vtysh -c 'show ip bgp summary'
      register: bgp_summary
      changed_when: false
      failed_when: bgp_summary.rc != 0

    - name: Verify OSPF daemon operational
      command: vtysh -c 'show ip ospf neighbor'
      register: ospf_neighbors
      changed_when: false
      failed_when: ospf_neighbors.rc != 0
```

## Verification and Assertions

### Phase 1: Configuration State

- FRR configuration file exists and is valid
- Baseline configuration still active (not corrupted by failed tests)
- Configuration syntax passes vtysh validation

### Phase 2: Daemon Health

- All enabled daemons (bgpd, ospfd, zebra) are running
- Daemon processes healthy (using systemctl status checks)
- No crashed or failed daemon states

### Phase 3: Backup Integrity

- Backup directory exists with proper permissions
- Backup files contain valid FRR configurations
- Backup rotation working (only keeping configured number of backups)
- Latest backup matches current running config

### Phase 4: Idempotence Check

- Re-run role with same baseline config
- Assert: changed=0 on all tasks
- Confirms system stable after validation testing

## Success Criteria

### Required for Success

✅ **All validation layers working:**
- Ansible variable validation catches type errors, format errors
- FRR syntax validation catches configuration syntax errors
- System state preserved on all validation failures

✅ **Clear error messages:**
- Each validation failure provides actionable error message
- Error messages reference the specific variable/config causing failure
- Users can fix issues without consulting documentation

✅ **Safe failure modes:**
- No config files modified when validation fails
- Daemons continue running with previous valid config
- Backups preserved and not corrupted

✅ **Recovery verified:**
- Can fix invalid config and successfully re-deploy
- System returns to healthy state after recovery
- Idempotence maintained after recovery

### Performance Targets

- Phase 1 (input validation): < 20 seconds
- Phase 2 (deployment validation): < 4 minutes
- Total test time: < 5 minutes

## Design Decisions and Trade-offs

### Two-Phase Testing vs Single-Phase

**Chosen:** Two-phase testing (Ansible validation without containers, deployment validation with containers)

**Rationale:**
- Separating Ansible validation from FRR validation dramatically speeds up test suite
- Most validation happens at Ansible layer, can be tested quickly on localhost
- Only syntax/runtime validation needs actual FRR environment

**Trade-off:** More complex test structure, but worth it for 50%+ speed improvement

### Balanced Coverage vs Exhaustive Testing

**Chosen:** Test 2-3 failures per layer

**Rationale:**
- Testing representative failures from each layer validates the framework works
- Avoids maintenance burden of exhaustive edge case testing
- Covers common user errors (type mismatches, invalid IPs, bad CIDR notation)

**Trade-off:** Won't catch every possible edge case, but sufficient to prove validation framework is working

### Single Container vs Multi-Node

**Chosen:** Single container for deployment validation

**Rationale:**
- Validation logic is per-host, doesn't require multi-router interaction
- Faster test execution with single container
- Sufficient to test syntax validation and recovery mechanisms

**Trade-off:** Less realistic than multi-protocol scenario, but validation testing doesn't need full topology

### Block/Rescue vs Custom Expect-Failure Module

**Chosen:** Standard Ansible block/rescue pattern

**Rationale:**
- Native Ansible pattern, no custom modules needed
- Well understood by Ansible users
- Easier to maintain

**Trade-off:** Slightly more verbose than hypothetical custom module, but more maintainable

## Expected Test Runtime

**Estimated Duration:** 4-5 minutes

**Breakdown:**
- Create (1 container): ~20s
- Prepare (FRR install): ~30s
- Converge (baseline config): ~30s
- Phase 1 validation tests (localhost): ~15s
- Phase 2 validation tests (deployment): ~60s
- Verify (final state): ~20s
- Idempotence: ~30s
- Destroy: ~15s

**Total:** ~220-280 seconds (3.5-4.5 minutes)

## Implementation Plan

**Next Steps:**

1. Create `molecule/validation/` directory
2. Write `molecule.yml` with single debian:bookworm platform
3. Create `prepare.yml` to install FRR
4. Create `converge.yml` with baseline config
5. Create `validate_input.yml` with Phase 1 tests
6. Create `validate_deployment.yml` with Phase 2 tests
7. Create `verify.yml` for final state verification
8. Test scenario: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule test -s validation`
9. Debug and iterate until all validations pass
10. Git commit: "test(validation): add comprehensive validation scenario"

**Implementation Approach:**

Use subagent-driven development for systematic implementation with code review between steps.

---

## Approval

**Design Status:** ✅ Complete and ready for implementation

**Ready to Proceed:** Yes
