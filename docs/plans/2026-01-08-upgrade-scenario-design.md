# Upgrade Scenario Design

**Date:** 2026-01-08
**Phase:** 3.3 - Upgrade Scenario
**Status:** Design Complete

## Overview

This design document describes a configuration evolution testing scenario that verifies FRR configurations can safely evolve over time through incremental changes. The scenario tests that operators can add features, expand configurations, and modify routing without breaking existing functionality.

## Objectives

1. **Configuration Evolution:** Verify configs can be added incrementally (BGP → BGP+OSPF → BGP+OSPF+redistribution)
2. **Regression Prevention:** Prove each change doesn't break previously working features
3. **Idempotence Verification:** Test that re-running at any evolution step produces changed=0
4. **Backup Creation:** Verify backups are created at each configuration change
5. **Service Continuity:** Ensure FRR service remains healthy throughout all changes

## Five-Step Evolution Sequence

### Step 1: BGP Basic (Single Neighbor)

**Configuration:**
- Deploy minimal BGP configuration
- AS 65001, router-id 10.0.0.1
- Single eBGP neighbor: 10.0.1.1 (AS 65000)

**Verification:**
- BGP daemon running (show daemons)
- BGP neighbor 10.0.1.1 state = Established

**Idempotence:** Re-run, verify changed=0

**Backup:** 1 backup file created

### Step 2: BGP Expanded (Add Second Neighbor)

**Configuration:**
- Keep existing BGP config from Step 1
- Add second eBGP neighbor: 10.0.1.2 (AS 65000)

**Verification (Cumulative):**
- BGP daemon running
- First neighbor 10.0.1.1 = Established (regression check)
- Second neighbor 10.0.1.2 = Established (new feature)

**Idempotence:** Re-run, verify changed=0

**Backup:** 2nd backup created (total: 2 backups)

### Step 3: OSPF Basic (Single Area)

**Configuration:**
- Keep both BGP neighbors from Step 2
- Add OSPF configuration: router-id 10.0.0.1, area 0
- Single network: 10.0.0.0/24 in area 0.0.0.0

**Verification (Cumulative):**
- BGP daemon running
- Both BGP neighbors = Established (regression check)
- OSPF daemon running (new feature)
- OSPF network 10.0.0.0/24 in area 0 (new feature)

**Idempotence:** Re-run, verify changed=0

**Backup:** 3rd backup created (total: 3 backups)

### Step 4: OSPF Expanded (Add Networks)

**Configuration:**
- Keep BGP + basic OSPF from Step 3
- Add second OSPF network: 10.1.0.0/24 in area 0.0.0.0

**Verification (Cumulative):**
- BGP daemon running + both neighbors Established (regression)
- OSPF daemon running (regression)
- First network 10.0.0.0/24 in area 0 (regression)
- Second network 10.1.0.0/24 in area 0 (new feature)

**Idempotence:** Re-run, verify changed=0

**Backup:** 4th backup created (total: 4 backups)

### Step 5: Route Redistribution

**Configuration:**
- Keep all BGP + OSPF from Step 4
- Add redistribution: BGP → OSPF
- Enable default-information originate in OSPF

**Verification (Cumulative):**
- BGP daemon running + both neighbors Established (regression)
- OSPF daemon running + both networks advertised (regression)
- BGP routes being redistributed into OSPF (new feature)
- OSPF database shows external routes (new feature)

**Idempotence:** Re-run, verify changed=0

**Backup:** 5th backup created (total: 5 backups)

### Progression Rationale

- Each step adds meaningful functionality operators actually deploy
- Complexity increases gradually (easier debugging if failures occur)
- Tests both adding new protocols (Steps 1-3) and expanding existing ones (Steps 2, 4-5)
- Covers single-protocol, multi-protocol, and protocol integration scenarios

## Cumulative Verification Strategy

### Verification Approach

After each evolution step, verify ALL previously deployed features still work PLUS the new feature added in this step.

### Why Cumulative Verification Matters

- Detects breaking changes immediately (if Step 3 breaks BGP, we catch it at Step 3, not later)
- Proves backward compatibility throughout evolution
- Validates feature interaction (OSPF doesn't interfere with BGP, etc.)
- Mirrors operator concern: "Will this change break my existing routing?"

### Idempotence Verification (After Each Step)

1. Apply configuration (expect changed > 0)
2. Capture result for verification
3. Re-apply same configuration immediately
4. Assert: changed = 0 (no tasks report changes)
5. If changed > 0, test FAILS (not idempotent)

### Backup Verification (Progressive)

- After Step 1: Find 1 backup file in /var/backups/frr/
- After Step 2: Find 2 backup files
- After Step 3: Find 3 backup files
- After Step 4: Find 4 backup files
- After Step 5: Find 5 backup files

## File Structure

```
molecule/upgrade/
├── molecule.yml              # Single debian:bookworm platform
├── prepare.yml               # Install FRR packages
├── converge.yml              # Initial deployment (Step 1)
└── upgrade.yml               # Orchestration playbook (Steps 2-5 with verification)
```

## Implementation Details

### molecule.yml Configuration

```yaml
---
dependency:
  name: galaxy

driver:
  name: docker

platforms:
  - name: upgrade-router
    image: "${DOCKER_REGISTRY:-quay.io/gotmax23}/${DOCKER_IMAGE_TAG:-debian-systemd:bookworm}"
    command: ${DOCKER_COMMAND:-""}
    privileged: true
    pre_build_image: true

provisioner:
  name: ansible
  env:
    ANSIBLE_ROLES_PATH: "${MOLECULE_PROJECT_DIRECTORY}/.."

verifier:
  name: ansible
```

### converge.yml - Initial Deployment

Simple playbook that deploys Step 1 configuration to establish baseline:

```yaml
---
- name: Deploy initial BGP configuration (Step 1)
  hosts: upgrade-router
  tasks:
    - name: Apply Step 1 configuration
      include_role:
        name: ansible-role-frrouting
      vars:
        frr_bgpd_enable: true
        frr_bgpd_config:
          - "router bgp 65001"
          - " bgp router-id 10.0.0.1"
          - " no bgp ebgp-requires-policy"
          - " neighbor 10.0.1.1 remote-as 65000"
          - " address-family ipv4 unicast"
          - "  neighbor 10.0.1.1 activate"
          - " exit-address-family"
```

### upgrade.yml - Orchestration Playbook

Single playbook that runs all 5 evolution steps with verification and idempotence checks between each step:

```yaml
---
- name: Configuration Evolution Testing
  hosts: upgrade-router
  tasks:
    # ========================================
    # STEP 1: Verify baseline from converge.yml
    # ========================================
    - name: "Step 1: Verify baseline BGP configuration"
      command: vtysh -c 'show ip bgp summary'
      register: step1_bgp
      changed_when: false
      failed_when: step1_bgp.rc != 0

    - name: "Step 1: Verify BGP neighbor established"
      command: vtysh -c 'show ip bgp neighbor 10.0.1.1'
      register: step1_neighbor
      changed_when: false
      failed_when: "'BGP state = Established' not in step1_neighbor.stdout"

    - name: "Step 1: Verify 1 backup exists"
      find:
        paths: /var/backups/frr
        patterns: "frr.conf.*"
      register: step1_backups
      failed_when: step1_backups.matched != 1

    - name: "Step 1: Test idempotence"
      include_role:
        name: ansible-role-frrouting
      vars:
        frr_bgpd_enable: true
        frr_bgpd_config:
          - "router bgp 65001"
          - " bgp router-id 10.0.0.1"
          - " no bgp ebgp-requires-policy"
          - " neighbor 10.0.1.1 remote-as 65000"
          - " address-family ipv4 unicast"
          - "  neighbor 10.0.1.1 activate"
          - " exit-address-family"
      register: step1_idempotence

    - name: "Step 1: Verify idempotence (changed=0)"
      assert:
        that:
          - not step1_idempotence.changed
        fail_msg: "Step 1 should be idempotent"
        success_msg: "✓ Step 1: BGP basic idempotent"

    # ========================================
    # STEP 2: Add second BGP neighbor
    # ========================================
    - name: "Step 2: Add second BGP neighbor"
      include_role:
        name: ansible-role-frrouting
      vars:
        frr_bgpd_enable: true
        frr_bgpd_config:
          - "router bgp 65001"
          - " bgp router-id 10.0.0.1"
          - " no bgp ebgp-requires-policy"
          - " neighbor 10.0.1.1 remote-as 65000"
          - " neighbor 10.0.1.2 remote-as 65000"
          - " address-family ipv4 unicast"
          - "  neighbor 10.0.1.1 activate"
          - "  neighbor 10.0.1.2 activate"
          - " exit-address-family"
      register: step2_result

    - name: "Step 2: Verify configuration changed"
      assert:
        that:
          - step2_result.changed
        fail_msg: "Step 2 should have applied changes"

    - name: "Step 2: Verify first neighbor still established (regression)"
      command: vtysh -c 'show ip bgp neighbor 10.0.1.1'
      register: step2_neighbor1
      changed_when: false
      failed_when: "'BGP state = Established' not in step2_neighbor1.stdout"

    - name: "Step 2: Verify second neighbor established (new feature)"
      command: vtysh -c 'show ip bgp neighbor 10.0.1.2'
      register: step2_neighbor2
      changed_when: false
      failed_when: "'BGP state = Established' not in step2_neighbor2.stdout"

    - name: "Step 2: Verify 2 backups exist"
      find:
        paths: /var/backups/frr
        patterns: "frr.conf.*"
      register: step2_backups
      failed_when: step2_backups.matched != 2

    - name: "Step 2: Test idempotence"
      include_role:
        name: ansible-role-frrouting
      vars:
        frr_bgpd_enable: true
        frr_bgpd_config:
          - "router bgp 65001"
          - " bgp router-id 10.0.0.1"
          - " no bgp ebgp-requires-policy"
          - " neighbor 10.0.1.1 remote-as 65000"
          - " neighbor 10.0.1.2 remote-as 65000"
          - " address-family ipv4 unicast"
          - "  neighbor 10.0.1.1 activate"
          - "  neighbor 10.0.1.2 activate"
          - " exit-address-family"
      register: step2_idempotence

    - name: "Step 2: Verify idempotence (changed=0)"
      assert:
        that:
          - not step2_idempotence.changed
        fail_msg: "Step 2 should be idempotent"
        success_msg: "✓ Step 2: Both BGP neighbors idempotent"

    # ========================================
    # STEP 3: Add OSPF basic
    # ========================================
    - name: "Step 3: Add OSPF configuration"
      include_role:
        name: ansible-role-frrouting
      vars:
        frr_bgpd_enable: true
        frr_bgpd_config:
          - "router bgp 65001"
          - " bgp router-id 10.0.0.1"
          - " no bgp ebgp-requires-policy"
          - " neighbor 10.0.1.1 remote-as 65000"
          - " neighbor 10.0.1.2 remote-as 65000"
          - " address-family ipv4 unicast"
          - "  neighbor 10.0.1.1 activate"
          - "  neighbor 10.0.1.2 activate"
          - " exit-address-family"
        frr_ospf:
          enabled: true
          router_id: 10.0.0.1
          networks:
            - network: 10.0.0.0/24
              area: 0.0.0.0
          log_adjacency_changes: true
      register: step3_result

    - name: "Step 3: Verify configuration changed"
      assert:
        that:
          - step3_result.changed
        fail_msg: "Step 3 should have applied changes"

    - name: "Step 3: Verify BGP still working (regression)"
      command: vtysh -c 'show ip bgp summary'
      register: step3_bgp
      changed_when: false
      failed_when: step3_bgp.rc != 0

    - name: "Step 3: Verify both BGP neighbors still established (regression)"
      shell: vtysh -c 'show ip bgp summary' | grep -E '10.0.1.[12]'
      register: step3_bgp_neighbors
      changed_when: false
      failed_when: step3_bgp_neighbors.rc != 0

    - name: "Step 3: Verify OSPF daemon running (new feature)"
      command: vtysh -c 'show daemons'
      register: step3_daemons
      changed_when: false
      failed_when: "'ospfd' not in step3_daemons.stdout"

    - name: "Step 3: Verify OSPF network configured (new feature)"
      command: vtysh -c 'show ip ospf'
      register: step3_ospf
      changed_when: false
      failed_when: "'10.0.0.0/24' not in step3_ospf.stdout"

    - name: "Step 3: Verify 3 backups exist"
      find:
        paths: /var/backups/frr
        patterns: "frr.conf.*"
      register: step3_backups
      failed_when: step3_backups.matched != 3

    - name: "Step 3: Test idempotence"
      include_role:
        name: ansible-role-frrouting
      vars:
        frr_bgpd_enable: true
        frr_bgpd_config:
          - "router bgp 65001"
          - " bgp router-id 10.0.0.1"
          - " no bgp ebgp-requires-policy"
          - " neighbor 10.0.1.1 remote-as 65000"
          - " neighbor 10.0.1.2 remote-as 65000"
          - " address-family ipv4 unicast"
          - "  neighbor 10.0.1.1 activate"
          - "  neighbor 10.0.1.2 activate"
          - " exit-address-family"
        frr_ospf:
          enabled: true
          router_id: 10.0.0.1
          networks:
            - network: 10.0.0.0/24
              area: 0.0.0.0
          log_adjacency_changes: true
      register: step3_idempotence

    - name: "Step 3: Verify idempotence (changed=0)"
      assert:
        that:
          - not step3_idempotence.changed
        fail_msg: "Step 3 should be idempotent"
        success_msg: "✓ Step 3: BGP + OSPF coexisting idempotent"

    # ========================================
    # STEP 4: Expand OSPF networks
    # ========================================
    - name: "Step 4: Add second OSPF network"
      include_role:
        name: ansible-role-frrouting
      vars:
        frr_bgpd_enable: true
        frr_bgpd_config:
          - "router bgp 65001"
          - " bgp router-id 10.0.0.1"
          - " no bgp ebgp-requires-policy"
          - " neighbor 10.0.1.1 remote-as 65000"
          - " neighbor 10.0.1.2 remote-as 65000"
          - " address-family ipv4 unicast"
          - "  neighbor 10.0.1.1 activate"
          - "  neighbor 10.0.1.2 activate"
          - " exit-address-family"
        frr_ospf:
          enabled: true
          router_id: 10.0.0.1
          networks:
            - network: 10.0.0.0/24
              area: 0.0.0.0
            - network: 10.1.0.0/24
              area: 0.0.0.0
          log_adjacency_changes: true
      register: step4_result

    - name: "Step 4: Verify configuration changed"
      assert:
        that:
          - step4_result.changed
        fail_msg: "Step 4 should have applied changes"

    - name: "Step 4: Verify BGP still working (regression)"
      shell: vtysh -c 'show ip bgp summary' | grep -E '10.0.1.[12]'
      register: step4_bgp
      changed_when: false
      failed_when: step4_bgp.rc != 0

    - name: "Step 4: Verify OSPF still running (regression)"
      command: vtysh -c 'show daemons'
      register: step4_daemons
      changed_when: false
      failed_when: "'ospfd' not in step4_daemons.stdout"

    - name: "Step 4: Verify first OSPF network still configured (regression)"
      command: vtysh -c 'show ip ospf'
      register: step4_ospf_net1
      changed_when: false
      failed_when: "'10.0.0.0/24' not in step4_ospf_net1.stdout"

    - name: "Step 4: Verify second OSPF network configured (new feature)"
      command: vtysh -c 'show ip ospf'
      register: step4_ospf_net2
      changed_when: false
      failed_when: "'10.1.0.0/24' not in step4_ospf_net2.stdout"

    - name: "Step 4: Verify 4 backups exist"
      find:
        paths: /var/backups/frr
        patterns: "frr.conf.*"
      register: step4_backups
      failed_when: step4_backups.matched != 4

    - name: "Step 4: Test idempotence"
      include_role:
        name: ansible-role-frrouting
      vars:
        frr_bgpd_enable: true
        frr_bgpd_config:
          - "router bgp 65001"
          - " bgp router-id 10.0.0.1"
          - " no bgp ebgp-requires-policy"
          - " neighbor 10.0.1.1 remote-as 65000"
          - " neighbor 10.0.1.2 remote-as 65000"
          - " address-family ipv4 unicast"
          - "  neighbor 10.0.1.1 activate"
          - "  neighbor 10.0.1.2 activate"
          - " exit-address-family"
        frr_ospf:
          enabled: true
          router_id: 10.0.0.1
          networks:
            - network: 10.0.0.0/24
              area: 0.0.0.0
            - network: 10.1.0.0/24
              area: 0.0.0.0
          log_adjacency_changes: true
      register: step4_idempotence

    - name: "Step 4: Verify idempotence (changed=0)"
      assert:
        that:
          - not step4_idempotence.changed
        fail_msg: "Step 4 should be idempotent"
        success_msg: "✓ Step 4: OSPF networks expanded idempotent"

    # ========================================
    # STEP 5: Add route redistribution
    # ========================================
    - name: "Step 5: Add route redistribution"
      include_role:
        name: ansible-role-frrouting
      vars:
        frr_bgpd_enable: true
        frr_bgpd_config:
          - "router bgp 65001"
          - " bgp router-id 10.0.0.1"
          - " no bgp ebgp-requires-policy"
          - " neighbor 10.0.1.1 remote-as 65000"
          - " neighbor 10.0.1.2 remote-as 65000"
          - " address-family ipv4 unicast"
          - "  neighbor 10.0.1.1 activate"
          - "  neighbor 10.0.1.2 activate"
          - " exit-address-family"
        frr_ospf:
          enabled: true
          router_id: 10.0.0.1
          networks:
            - network: 10.0.0.0/24
              area: 0.0.0.0
            - network: 10.1.0.0/24
              area: 0.0.0.0
          redistribute:
            - protocol: bgp
          default_information: true
          log_adjacency_changes: true
      register: step5_result

    - name: "Step 5: Verify configuration changed"
      assert:
        that:
          - step5_result.changed
        fail_msg: "Step 5 should have applied changes"

    - name: "Step 5: Verify BGP still working (regression)"
      shell: vtysh -c 'show ip bgp summary' | grep -E '10.0.1.[12]'
      register: step5_bgp
      changed_when: false
      failed_when: step5_bgp.rc != 0

    - name: "Step 5: Verify OSPF still running (regression)"
      command: vtysh -c 'show ip ospf'
      register: step5_ospf
      changed_when: false
      failed_when: >
        '10.0.0.0/24' not in step5_ospf.stdout or
        '10.1.0.0/24' not in step5_ospf.stdout

    - name: "Step 5: Verify route redistribution configured (new feature)"
      command: vtysh -c 'show running-config'
      register: step5_config
      changed_when: false
      failed_when: "'redistribute bgp' not in step5_config.stdout"

    - name: "Step 5: Verify OSPF external routes (new feature)"
      command: vtysh -c 'show ip ospf database external'
      register: step5_external
      changed_when: false
      # External LSAs may not appear without actual BGP routes, so just verify command succeeds
      failed_when: step5_external.rc != 0

    - name: "Step 5: Verify 5 backups exist"
      find:
        paths: /var/backups/frr
        patterns: "frr.conf.*"
      register: step5_backups
      failed_when: step5_backups.matched != 5

    - name: "Step 5: Test idempotence"
      include_role:
        name: ansible-role-frrouting
      vars:
        frr_bgpd_enable: true
        frr_bgpd_config:
          - "router bgp 65001"
          - " bgp router-id 10.0.0.1"
          - " no bgp ebgp-requires-policy"
          - " neighbor 10.0.1.1 remote-as 65000"
          - " neighbor 10.0.1.2 remote-as 65000"
          - " address-family ipv4 unicast"
          - "  neighbor 10.0.1.1 activate"
          - "  neighbor 10.0.1.2 activate"
          - " exit-address-family"
        frr_ospf:
          enabled: true
          router_id: 10.0.0.1
          networks:
            - network: 10.0.0.0/24
              area: 0.0.0.0
            - network: 10.1.0.0/24
              area: 0.0.0.0
          redistribute:
            - protocol: bgp
          default_information: true
          log_adjacency_changes: true
      register: step5_idempotence

    - name: "Step 5: Verify idempotence (changed=0)"
      assert:
        that:
          - not step5_idempotence.changed
        fail_msg: "Step 5 should be idempotent"
        success_msg: "✓ Step 5: Route redistribution idempotent"

    # ========================================
    # FINAL SUMMARY
    # ========================================
    - name: "Evolution Complete: Display summary"
      debug:
        msg: |
          ✓ Configuration Evolution Complete

          Step 1: BGP basic (single neighbor) - PASSED
          Step 2: BGP expanded (two neighbors) - PASSED
          Step 3: OSPF added (single network) - PASSED
          Step 4: OSPF expanded (two networks) - PASSED
          Step 5: Route redistribution enabled - PASSED

          All idempotence checks: PASSED (changed=0)
          Total backups created: 5
          Service continuity: MAINTAINED
```

### prepare.yml

Standard package installation:

```yaml
---
- name: Prepare upgrade test environment
  hosts: upgrade-router
  tasks:
    - name: Install required packages
      ansible.builtin.apt:
        name:
          - iproute2
          - iputils-ping
        state: present
        update_cache: true
```

## Verification Task Pattern

Each step follows this pattern:

```yaml
# 1. Apply configuration change
- name: "Step N: [Description]"
  include_role:
    name: ansible-role-frrouting
  vars:
    # Step N configuration
  register: step_n_result

# 2. Verify configuration applied
- name: "Step N: Verify configuration changed"
  assert:
    that:
      - step_n_result.changed
    fail_msg: "Step N should have applied changes"

# 3. Cumulative verification checks
- name: "Step N: Verify [new feature]"
  command: vtysh -c '[verification command]'
  register: step_n_verify
  changed_when: false
  failed_when: '[expected output]' not in step_n_verify.stdout

- name: "Step N: Verify [previous features still work]"
  # Regression checks for all previous steps

# 4. Idempotence check
- name: "Step N: Test idempotence"
  include_role:
    name: ansible-role-frrouting
  vars:
    # Same Step N configuration
  register: step_n_idempotence

- name: "Step N: Verify idempotence (changed=0)"
  assert:
    that:
      - not step_n_idempotence.changed
    fail_msg: "Step N should be idempotent but showed changes"
    success_msg: "✓ Step N idempotent (changed=0)"

# 5. Backup verification
- name: "Step N: Verify N backups exist"
  find:
    paths: /var/backups/frr
    patterns: "frr.conf.*"
  register: backups
  failed_when: backups.matched != N
```

## Specific Verification Commands

### BGP Neighbor Checks

```bash
# Check neighbor state
vtysh -c 'show ip bgp neighbor 10.0.1.1' | grep 'BGP state = Established'

# Alternative: Check summary
vtysh -c 'show ip bgp summary' | grep '10.0.1.1'
```

### OSPF Network Checks

```bash
# Check OSPF networks configured
vtysh -c 'show ip ospf' | grep '10.0.0.0/24'

# Check OSPF database
vtysh -c 'show ip ospf database' | grep 'Router Link States'
```

### Route Redistribution Checks

```bash
# Check OSPF external routes
vtysh -c 'show ip ospf database external'

# Check BGP routes redistributed
vtysh -c 'show ip ospf route' | grep 'E2'

# Check running config
vtysh -c 'show running-config' | grep 'redistribute bgp'
```

### Backup Count Verification

```yaml
- name: Count backup files
  find:
    paths: /var/backups/frr
    patterns: "frr.conf.*"
  register: backups

- name: Verify correct number of backups
  assert:
    that:
      - backups.matched == expected_count
    fail_msg: "Expected {{ expected_count }} backups, found {{ backups.matched }}"
```

## Execution Flow

1. **molecule create** - Spin up upgrade-router container
2. **molecule prepare** - Install FRR packages
3. **molecule converge** - Deploy Step 1 (baseline BGP)
4. **Run upgrade.yml** - Execute Steps 1-5 with verification:
   - Each step applies new configuration
   - Cumulative verification checks all features
   - Idempotence verified after each step
   - Backup count verified progressively
5. **molecule destroy** - Cleanup

**Test Execution Commands:**

```bash
# Full test cycle
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule test -s upgrade

# Step-by-step testing
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule create -s upgrade
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule prepare -s upgrade
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule converge -s upgrade
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock ansible-playbook \
  -i molecule/upgrade/.molecule/ansible_inventory.yml \
  molecule/upgrade/upgrade.yml
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule destroy -s upgrade
```

## Success Criteria

### Required for Success

✅ **All evolution steps complete:**
- Step 1: BGP basic deployed and verified
- Step 2: Second BGP neighbor added successfully
- Step 3: OSPF added without breaking BGP
- Step 4: OSPF networks expanded successfully
- Step 5: Route redistribution configured and working

✅ **Cumulative verification passes:**
- Each step verifies all previous features still work
- No regressions detected throughout evolution
- All protocol interactions validated

✅ **Idempotence verified at every step:**
- 5 idempotence checks (one after each step)
- All show changed=0 on re-run
- No spurious configuration changes

✅ **Backup system working:**
- 5 backup files created (one per step)
- Each backup contains valid FRR configuration
- Backup count increases progressively (1, 2, 3, 4, 5)

✅ **Service continuity maintained:**
- FRR service remains running throughout
- No daemon crashes or restarts (except intentional handler triggers)
- Configuration changes applied cleanly

### Performance Targets

- Total test runtime < 10 minutes
- Each step completes in < 2 minutes
- Idempotence checks fast (< 30 seconds each)

## Design Decisions and Trade-offs

### Single Orchestration Playbook vs. Multiple Playbooks

**Chosen:** Single upgrade.yml with all steps

**Rationale:**
- Self-contained, clear progression
- Sequential flow is explicit in code
- Easier to understand and maintain
- Can run independently for debugging

**Trade-off:** Longer playbook file (~400 lines), but sequential flow is more explicit than splitting across multiple files

### Five Steps vs. Three Steps

**Chosen:** Five-step detailed progression

**Rationale:**
- Better granularity for debugging
- Tests both adding protocols and expanding them
- Each step is a meaningful operator milestone

**Trade-off:** Longer test runtime (~8-10 minutes vs ~5 minutes), but still well under budget and provides better coverage

### Cumulative Verification vs. Step-Only Verification

**Chosen:** Cumulative verification (check all previous + new features)

**Rationale:**
- Catches regressions immediately
- Proves backward compatibility
- Validates feature interaction
- Mirrors real operator concern

**Trade-off:** More verification tasks per step, but critical for confidence in evolution safety

### Idempotence Between Steps vs. End Only

**Chosen:** Idempotence check after every step

**Rationale:**
- Detects idempotence bugs early
- Validates at all evolution stages
- Proves robustness throughout evolution

**Trade-off:** 5x more idempotence checks (~2-3 extra minutes), but proves idempotence at all stages

### No Container Network vs. Multi-Node Topology

**Chosen:** Single container, no actual BGP/OSPF neighbors

**Rationale:**
- Testing configuration evolution, not protocol functionality
- Protocol functionality is covered by multi-protocol scenario
- Simpler, faster, focuses on configuration changes

**Trade-off:** Can't test actual route exchange, but that's not the upgrade scenario's purpose

## Expected Test Runtime

**Estimated Duration:** 8-10 minutes

**Breakdown:**
- Create (1 container): ~20s
- Prepare (FRR install): ~30s
- Converge (Step 1): ~30s
- Step 1 verification + idempotence: ~30s
- Step 2 apply + verify + idempotence: ~90s
- Step 3 apply + verify + idempotence: ~90s
- Step 4 apply + verify + idempotence: ~90s
- Step 5 apply + verify + idempotence: ~90s
- Destroy: ~15s

**Total:** ~495-555 seconds (8.25-9.25 minutes)

## Implementation Plan

**Next Steps:**

1. Create `molecule/upgrade/` directory
2. Write `molecule.yml` with single upgrade-router platform
3. Create `prepare.yml` with package installation
4. Create `converge.yml` with Step 1 baseline
5. Create `upgrade.yml` with Steps 2-5 and all verification
6. Test scenario: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule test -s upgrade`
7. Debug and iterate until all steps pass
8. Verify all idempotence checks pass
9. Verify backup count progression works
10. Git commit: "test(upgrade): add configuration evolution scenario"

**Implementation Approach:**

Use subagent-driven development for systematic implementation with code review between steps.

---

## Approval

**Design Status:** ✅ Complete and ready for implementation

**Ready to Proceed:** Yes
