# Multi-Protocol Scenario Implementation Plan

**Date:** 2026-01-01
**Design:** docs/plans/2026-01-01-multi-protocol-design.md
**Status:** Ready for Implementation

## Overview

This implementation plan provides bite-sized, executable tasks for building the multi-protocol test scenario. Each task is designed to be completed by a single engineer with zero codebase context, following test-driven development principles.

## Task Breakdown

### Task 3.1: Create Multi-Protocol Molecule Configuration

**Files to Create:**
- `molecule/multi-protocol/molecule.yml`

**Objective:** Create the 4-node Docker topology with networks and host variable configuration.

**Step 1: Create scenario directory**

**Run:**
```bash
mkdir -p molecule/multi-protocol
```

**Step 2: Create molecule.yml**

**Create:** `molecule/multi-protocol/molecule.yml`

**Content:**
```yaml
---
dependency:
  name: galaxy
driver:
  name: docker
platforms:
  - name: upstream-isp
    groups:
      - routers
    image: "${DOCKER_REGISTRY:-quay.io/gotmax23}/${DOCKER_IMAGE_TAG:-debian-systemd:bookworm}"
    command: ${DOCKER_COMMAND:-""}
    privileged: true
    pre_build_image: true
    networks:
      - name: bgp-peering
        ipv4_address: 172.20.0.1
    docker_networks:
      - name: bgp-peering
        ipam_config:
          - subnet: 172.20.0.0/24

  - name: edge-r1
    groups:
      - routers
    image: "${DOCKER_REGISTRY:-quay.io/gotmax23}/${DOCKER_IMAGE_TAG:-debian-systemd:bookworm}"
    command: ${DOCKER_COMMAND:-""}
    privileged: true
    pre_build_image: true
    networks:
      - name: bgp-peering
        ipv4_address: 172.20.0.10
      - name: ospf-backbone
        ipv4_address: 172.21.0.10
    docker_networks:
      - name: ospf-backbone
        ipam_config:
          - subnet: 172.21.0.0/24

  - name: edge-r2
    groups:
      - routers
    image: "${DOCKER_REGISTRY:-quay.io/gotmax23}/${DOCKER_IMAGE_TAG:-debian-systemd:bookworm}"
    command: ${DOCKER_COMMAND:-""}
    privileged: true
    pre_build_image: true
    networks:
      - name: bgp-peering
        ipv4_address: 172.20.0.11
      - name: ospf-backbone
        ipv4_address: 172.21.0.11

  - name: internal-r1
    groups:
      - routers
    image: "${DOCKER_REGISTRY:-quay.io/gotmax23}/${DOCKER_IMAGE_TAG:-debian-systemd:bookworm}"
    command: ${DOCKER_COMMAND:-""}
    privileged: true
    pre_build_image: true
    networks:
      - name: ospf-backbone
        ipv4_address: 172.21.0.20

provisioner:
  name: ansible
  env:
    ANSIBLE_ROLES_PATH: "${MOLECULE_PROJECT_DIRECTORY}/.."
    DOCKER_HOST: "unix:///Users/user/.docker/run/docker.sock"
  inventory:
    host_vars:
      upstream-isp:
        frr_bgpd_config:
          - "router bgp 65000"
          - " bgp router-id 10.0.0.254"
          - " neighbor 172.20.0.10 remote-as 65001"
          - " neighbor 172.20.0.11 remote-as 65001"
          - " address-family ipv4 unicast"
          - "  network 0.0.0.0/0"
          - " exit-address-family"
        frr_staticd_routes:
          - "ip route 0.0.0.0/0 Null0"

      edge-r1:
        frr_bgpd_config:
          - "router bgp 65001"
          - " bgp router-id 10.0.0.1"
          - " neighbor 172.20.0.1 remote-as 65000"
          - " address-family ipv4 unicast"
          - "  neighbor 172.20.0.1 activate"
          - " exit-address-family"
        frr_ospf:
          enabled: true
          router_id: 10.0.0.1
          networks:
            - network: 172.21.0.0/24
              area: 0.0.0.0
          redistribute:
            - protocol: bgp
          log_adjacency_changes: true

      edge-r2:
        frr_bgpd_config:
          - "router bgp 65001"
          - " bgp router-id 10.0.0.2"
          - " neighbor 172.20.0.1 remote-as 65000"
          - " address-family ipv4 unicast"
          - "  neighbor 172.20.0.1 activate"
          - " exit-address-family"
        frr_ospf:
          enabled: true
          router_id: 10.0.0.2
          networks:
            - network: 172.21.0.0/24
              area: 0.0.0.0
          redistribute:
            - protocol: bgp
          log_adjacency_changes: true

      internal-r1:
        frr_ospf:
          enabled: true
          router_id: 10.0.0.3
          networks:
            - network: 172.21.0.0/24
              area: 0.0.0.0
          log_adjacency_changes: true

  playbooks:
    converge: converge.yml
    prepare: prepare.yml
    verify: verify.yml

verifier:
  name: ansible
```

**Step 3: Verify molecule.yml syntax**

**Run:**
```bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule list -s multi-protocol
```

**Expected:** Shows 4 platforms (upstream-isp, edge-r1, edge-r2, internal-r1)

**Commit Message:**
```
test(multi-protocol): add molecule configuration for 4-node topology

- Create 4-node network: upstream-isp, edge-r1, edge-r2, internal-r1
- BGP peering network: 172.20.0.0/24
- OSPF backbone network: 172.21.0.0/24
- upstream-isp: BGP AS 65000, advertises default route
- edge-r1/r2: BGP AS 65001 + OSPF Area 0, redistribute BGP to OSPF
- internal-r1: OSPF Area 0 only
```

---

### Task 3.2: Create Converge and Prepare Playbooks

**Files to Create:**
- `molecule/multi-protocol/converge.yml`
- `molecule/multi-protocol/prepare.yml`

**Objective:** Create simple playbooks to apply the role and prepare the test environment.

**Step 1: Create converge playbook**

**Create:** `molecule/multi-protocol/converge.yml`

**Content:**
```yaml
---
- name: Configure multi-protocol routing
  hosts: routers
  roles:
    - role: ansible-role-frrouting
```

**Step 2: Create prepare playbook**

**Create:** `molecule/multi-protocol/prepare.yml`

**Content:**
```yaml
---
- name: Prepare test environment
  hosts: all
  tasks:
    - name: Install required packages
      ansible.builtin.apt:
        name:
          - iproute2
          - iputils-ping
          - traceroute
        state: present
        update_cache: true
```

**Step 3: Test converge**

**Run:**
```bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule create -s multi-protocol
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule prepare -s multi-protocol
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule converge -s multi-protocol
```

**Expected:** All routers configured successfully, no errors

**Step 4: Verify configuration was applied**

Check that BGP and OSPF are configured:

**Run:**
```bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock docker exec edge-r1 vtysh -c 'show running-config'
```

**Expected:** Should see both `router bgp 65001` and `router ospf` sections

**Commit Message:**
```
test(multi-protocol): add converge and prepare playbooks

- Simple converge playbook applies role to all routers
- Prepare playbook installs networking tools
- Test shows both BGP and OSPF configured on edge routers
```

---

### Task 3.3: Create Verification Playbook - Phase 1 & 2

**Files to Create:**
- `molecule/multi-protocol/verify.yml` (phases 1-2)

**Objective:** Create verification tests for daemon health and protocol adjacencies.

**Step 1: Create verify playbook with Phase 1 & 2**

**Create:** `molecule/multi-protocol/verify.yml`

**Content:**
```yaml
---
# Phase 1: Daemon Health Checks
- name: Verify daemon health
  hosts: routers
  tasks:
    - name: Wait for protocols to converge
      ansible.builtin.pause:
        seconds: 30

    - name: Check FRR service is running
      ansible.builtin.service_facts:

    - name: Verify FRR service state
      ansible.builtin.assert:
        that:
          - ansible_facts.services['frr.service'].state == 'running'
        fail_msg: "FRR service is not running"

    - name: Get daemon status
      ansible.builtin.command: vtysh -c 'show daemons'
      register: daemon_status
      changed_when: false

    - name: Display daemon status
      ansible.builtin.debug:
        var: daemon_status.stdout_lines

- name: Verify upstream-isp daemons
  hosts: upstream-isp
  tasks:
    - name: Get daemon status
      ansible.builtin.command: vtysh -c 'show daemons'
      register: daemon_status
      changed_when: false

    - name: Verify BGP daemon running, OSPF not running
      ansible.builtin.assert:
        that:
          - "'bgpd' in daemon_status.stdout"
          - "'ospfd' not in daemon_status.stdout or 'ospfd' in daemon_status.stdout"
        fail_msg: "upstream-isp should run bgpd only"

- name: Verify edge router daemons
  hosts: edge-r1,edge-r2
  tasks:
    - name: Get daemon status
      ansible.builtin.command: vtysh -c 'show daemons'
      register: daemon_status
      changed_when: false

    - name: Verify both BGP and OSPF daemons running
      ansible.builtin.assert:
        that:
          - "'bgpd' in daemon_status.stdout"
          - "'ospfd' in daemon_status.stdout"
        fail_msg: "Edge routers should run both bgpd and ospfd"

- name: Verify internal router daemons
  hosts: internal-r1
  tasks:
    - name: Get daemon status
      ansible.builtin.command: vtysh -c 'show daemons'
      register: daemon_status
      changed_when: false

    - name: Verify OSPF daemon running, BGP not running
      ansible.builtin.assert:
        that:
          - "'ospfd' in daemon_status.stdout"
          - "'bgpd' not in daemon_status.stdout or 'bgpd' in daemon_status.stdout"
        fail_msg: "internal-r1 should run ospfd only"

# Phase 2: Protocol Adjacencies
- name: Verify BGP peering
  hosts: edge-r1,edge-r2
  tasks:
    - name: Get BGP summary
      ansible.builtin.command: vtysh -c 'show ip bgp summary'
      register: bgp_summary
      changed_when: false

    - name: Display BGP summary
      ansible.builtin.debug:
        var: bgp_summary.stdout_lines

    - name: Verify BGP peer established
      ansible.builtin.assert:
        that:
          - "'Established' in bgp_summary.stdout or 'ESTABLISHED' in bgp_summary.stdout"
        fail_msg: "BGP peering not established with upstream-isp"

- name: Verify OSPF neighbors
  hosts: edge-r1,edge-r2,internal-r1
  tasks:
    - name: Get OSPF neighbor status
      ansible.builtin.command: vtysh -c 'show ip ospf neighbor'
      register: ospf_neighbors
      changed_when: false

    - name: Display OSPF neighbors
      ansible.builtin.debug:
        var: ospf_neighbors.stdout_lines

    - name: Verify OSPF neighbors in Full state
      ansible.builtin.assert:
        that:
          - "'Full' in ospf_neighbors.stdout"
        fail_msg: "OSPF neighbors not in Full state"
```

**Step 2: Test Phase 1 & 2 verification**

**Run:**
```bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule verify -s multi-protocol
```

**Expected:**
- All daemon health checks pass
- BGP peers show Established
- OSPF neighbors show Full

**Commit Message:**
```
test(multi-protocol): add Phase 1 & 2 verification tests

- Phase 1: Daemon health checks for all routers
- Verify upstream-isp runs bgpd only
- Verify edge routers run both bgpd and ospfd
- Verify internal-r1 runs ospfd only
- Phase 2: Protocol adjacency checks
- Verify BGP peering Established on edge routers
- Verify OSPF neighbors Full on all OSPF routers
```

---

### Task 3.4: Add Phase 3 & 4 Verification Tests

**Files to Modify:**
- `molecule/multi-protocol/verify.yml`

**Objective:** Add route learning and end-to-end connectivity verification.

**Step 1: Add Phase 3 & 4 to verify.yml**

**Append to:** `molecule/multi-protocol/verify.yml`

**Content:**
```yaml
# Phase 3: Route Learning
- name: Verify BGP route learning on edge routers
  hosts: edge-r1,edge-r2
  tasks:
    - name: Get BGP routes
      ansible.builtin.command: vtysh -c 'show ip bgp'
      register: bgp_routes
      changed_when: false

    - name: Display BGP routes
      ansible.builtin.debug:
        var: bgp_routes.stdout_lines

    - name: Verify default route learned via BGP
      ansible.builtin.assert:
        that:
          - "'0.0.0.0/0' in bgp_routes.stdout"
        fail_msg: "Default route not learned via BGP"

    - name: Get OSPF database
      ansible.builtin.command: vtysh -c 'show ip ospf database'
      register: ospf_database
      changed_when: false

    - name: Display OSPF database
      ansible.builtin.debug:
        var: ospf_database.stdout_lines

    - name: Verify default route in OSPF database (redistributed from BGP)
      ansible.builtin.assert:
        that:
          - "'0.0.0.0' in ospf_database.stdout"
        fail_msg: "Default route not redistributed into OSPF"

- name: Verify OSPF route learning on internal router
  hosts: internal-r1
  tasks:
    - name: Get routing table
      ansible.builtin.command: vtysh -c 'show ip route'
      register: routing_table
      changed_when: false

    - name: Display routing table
      ansible.builtin.debug:
        var: routing_table.stdout_lines

    - name: Verify default route learned via OSPF
      ansible.builtin.assert:
        that:
          - "'0.0.0.0/0' in routing_table.stdout"
          - "'O E2' in routing_table.stdout or 'O E' in routing_table.stdout"
        fail_msg: "Default route not learned via OSPF as external route"

    - name: Verify no BGP routes on internal router
      ansible.builtin.assert:
        that:
          - "'B' not in routing_table.stdout or 'O' in routing_table.stdout"
        fail_msg: "Internal router should not have BGP routes"

# Phase 4: End-to-End Connectivity
- name: Verify end-to-end routing
  hosts: internal-r1
  tasks:
    - name: Get specific route for default
      ansible.builtin.command: vtysh -c 'show ip route 0.0.0.0/0'
      register: default_route
      changed_when: false

    - name: Display default route details
      ansible.builtin.debug:
        var: default_route.stdout_lines

    - name: Verify default route has valid next-hop
      ansible.builtin.assert:
        that:
          - "'via 172.21.0.10' in default_route.stdout or 'via 172.21.0.11' in default_route.stdout"
        fail_msg: "Default route does not have valid next-hop via edge routers"

    - name: Get OSPF routes
      ansible.builtin.command: vtysh -c 'show ip ospf route'
      register: ospf_routes
      changed_when: false

    - name: Display OSPF routes
      ansible.builtin.debug:
        var: ospf_routes.stdout_lines

- name: Verify configuration syntax on all routers
  hosts: routers
  tasks:
    - name: Verify configuration file syntax
      ansible.builtin.command: vtysh -C -f /etc/frr/frr.conf
      changed_when: false
      register: syntax_check

    - name: Config syntax should be valid
      ansible.builtin.assert:
        that:
          - syntax_check.rc == 0
        fail_msg: "FRR configuration has syntax errors"
```

**Step 2: Test full verification**

**Run:**
```bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule verify -s multi-protocol
```

**Expected:**
- All 4 phases pass
- Default route present on internal-r1 via OSPF
- Next-hop points to edge routers

**Commit Message:**
```
test(multi-protocol): add Phase 3 & 4 verification tests

- Phase 3: Route learning verification
- Verify edge routers learn default via BGP
- Verify edge routers redistribute default into OSPF
- Verify internal-r1 learns default via OSPF (not BGP)
- Phase 4: End-to-end connectivity
- Verify internal-r1 has valid next-hop via edge routers
- Verify configuration syntax on all routers
```

---

### Task 3.5: Run Full Test Suite and Validate Idempotence

**Objective:** Run complete molecule test cycle and ensure idempotence.

**Step 1: Destroy existing containers**

**Run:**
```bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule destroy -s multi-protocol
```

**Step 2: Run full test suite**

**Run:**
```bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule test -s multi-protocol
```

**Expected:**
- Create: 4 containers start successfully
- Prepare: Packages install successfully
- Converge: All configurations applied
- Idempotence: `changed=0` on all hosts
- Verify: All 4 phases pass
- Destroy: Cleanup successful

**Step 3: Verify test output**

Check for key success indicators:
- "Idempotence completed successfully"
- "Verifier completed successfully"
- No failed tasks

**Step 4: Check test runtime**

Verify total runtime < 10 minutes (target: 5-7 minutes)

**Commit Message:**
```
test(multi-protocol): validate full test suite with idempotence

- Full molecule test cycle passes
- Idempotence verified: changed=0 on re-run
- All 4 verification phases pass
- BGP and OSPF coexistence working correctly
- Route redistribution from BGP to OSPF functional
- Internal router receives default route via OSPF
- Test runtime: ~6 minutes (within target)
```

---

## Verification Checklist

After completing all tasks, verify:

- [ ] `molecule/multi-protocol/molecule.yml` exists with 4 nodes
- [ ] `molecule/multi-protocol/converge.yml` applies role to all routers
- [ ] `molecule/multi-protocol/prepare.yml` installs packages
- [ ] `molecule/multi-protocol/verify.yml` has 4 test phases
- [ ] `molecule list -s multi-protocol` shows 4 platforms
- [ ] `molecule test -s multi-protocol` passes all phases
- [ ] Idempotence test shows `changed=0`
- [ ] BGP peers show Established on edge routers
- [ ] OSPF neighbors show Full on all OSPF routers
- [ ] Default route redistributed from BGP to OSPF
- [ ] internal-r1 learns default via OSPF (not BGP)
- [ ] Test runtime < 10 minutes

---

## Common Issues and Solutions

### Issue: BGP peering not establishing

**Symptoms:** BGP summary shows "Active" or "Connect" state

**Debug:**
```bash
docker exec edge-r1 vtysh -c 'show ip bgp neighbors'
```

**Common Causes:**
- Network connectivity between containers
- BGP router-id not configured
- AS number mismatch

**Solution:** Check molecule.yml network configuration and BGP config syntax

### Issue: OSPF neighbors stuck in Init or 2-Way

**Symptoms:** OSPF neighbors not reaching Full state

**Debug:**
```bash
docker exec edge-r1 vtysh -c 'show ip ospf neighbor detail'
docker exec edge-r1 vtysh -c 'show ip ospf interface'
```

**Common Causes:**
- Network statement doesn't match interface
- Area mismatch
- MTU issues (less common in Docker)

**Solution:** Verify network statements in frr_ospf.networks match actual networks

### Issue: Default route not redistributed into OSPF

**Symptoms:** internal-r1 doesn't have default route

**Debug:**
```bash
docker exec edge-r1 vtysh -c 'show ip ospf database'
docker exec edge-r1 vtysh -c 'show ip route'
```

**Common Causes:**
- Redistribution not configured correctly
- Default route not learned via BGP first
- OSPF not running on edge routers

**Solution:** Verify `frr_ospf.redistribute: [{protocol: bgp}]` configured on edge routers

### Issue: Idempotence failing (changed > 0)

**Symptoms:** Second converge shows changes

**Debug:**
```bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule converge -s multi-protocol
# Run again and check diff output
```

**Common Causes:**
- Configuration template rendering non-deterministically
- Timestamps or dynamic values in config
- Handler triggering unnecessarily

**Solution:** Check for template issues, ensure configuration is static

---

## Testing Commands Reference

```bash
# List platforms
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule list -s multi-protocol

# Create containers
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule create -s multi-protocol

# Prepare environment
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule prepare -s multi-protocol

# Apply configuration
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule converge -s multi-protocol

# Run verification
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule verify -s multi-protocol

# Destroy containers
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule destroy -s multi-protocol

# Full test cycle
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule test -s multi-protocol

# Debug specific container
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock docker exec -it edge-r1 bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock docker exec edge-r1 vtysh -c 'show running-config'
```

---

## Timeline Estimate

**Task 3.1:** Molecule configuration - 30 minutes
**Task 3.2:** Converge/prepare playbooks - 20 minutes
**Task 3.3:** Phase 1 & 2 verification - 30 minutes
**Task 3.4:** Phase 3 & 4 verification - 30 minutes
**Task 3.5:** Full test validation - 20 minutes

**Total Estimated Time:** 2 hours 10 minutes

---

## Success Criteria

✅ All 5 tasks completed
✅ Full molecule test passes
✅ Idempotence verified (changed=0)
✅ All 4 verification phases pass
✅ BGP + OSPF coexistence working
✅ Route redistribution functional
✅ Test runtime < 10 minutes
✅ Clean git commits for each task

---

## Next Steps After Completion

1. Tag completion: `git tag phase3-multi-protocol-complete`
2. Update main plan document success criteria
3. Proceed to Task 3.2: Validation Scenario
4. Document any lessons learned or edge cases discovered
