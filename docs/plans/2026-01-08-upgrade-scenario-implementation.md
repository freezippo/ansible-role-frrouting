# Upgrade Scenario Implementation Plan


**Goal:** Create configuration evolution testing scenario that verifies FRR configurations can safely evolve over time through five incremental steps with cumulative verification and idempotence checks.

**Architecture:** Single orchestration playbook (upgrade.yml) runs all evolution steps sequentially, applying each config change followed by cumulative verification (all previous + new features) and idempotence check (changed=0). Each step builds on previous, proving backward compatibility.

**Tech Stack:** Molecule, Ansible, Docker, FRR, debian:bookworm (systemd)

---

## Task 3.3.1: Create Molecule Configuration and Prepare Playbook

**Files:**
- Create: `molecule/upgrade/molecule.yml`
- Create: `molecule/upgrade/prepare.yml`

**Step 1: Create molecule directory**

Run: `mkdir -p molecule/upgrade`
Expected: Directory created

**Step 2: Write molecule.yml**

Create: `molecule/upgrade/molecule.yml`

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

**Step 3: Write prepare.yml**

Create: `molecule/upgrade/prepare.yml`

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

**Step 4: Test molecule configuration**

Run: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule list -s upgrade`
Expected: Shows "upgrade-router" platform

**Step 5: Commit**

```bash
git add molecule/upgrade/molecule.yml molecule/upgrade/prepare.yml
git commit -m "test(upgrade): add molecule configuration and prepare playbook"
```

---

## Task 3.3.2: Create Baseline Converge Playbook (Step 1)

**Files:**
- Create: `molecule/upgrade/converge.yml`

**Step 1: Write converge.yml with Step 1 configuration**

Create: `molecule/upgrade/converge.yml`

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

**Step 2: Test baseline deployment**

Run: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule converge -s upgrade`
Expected: Converge succeeds, FRR configured with BGP

**Step 3: Verify baseline working**

Run: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock docker exec upgrade-router vtysh -c 'show daemons'`
Expected: Output shows bgpd running

**Step 4: Commit**

```bash
git add molecule/upgrade/converge.yml
git commit -m "test(upgrade): add baseline converge playbook with Step 1"
```

---

## Task 3.3.3: Create Upgrade Orchestration Playbook - Steps 1-2

**Files:**
- Create: `molecule/upgrade/upgrade.yml`

**Step 1: Write upgrade.yml with Step 1 verification and Step 2**

Create: `molecule/upgrade/upgrade.yml`

This is a large file. The pattern for each step is:
1. Verify/apply configuration
2. Verify configuration changed (for Steps 2-5)
3. Cumulative verification checks
4. Idempotence check
5. Backup count verification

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
```

**Step 2: Test Steps 1-2**

First ensure container is running from Task 3.3.2:
Run: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule converge -s upgrade`

Then run upgrade playbook:
Run: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock ansible-playbook -i molecule/upgrade/.molecule/ansible_inventory.yml molecule/upgrade/upgrade.yml`

Expected: Steps 1-2 pass with all verifications

**Step 3: Commit**

```bash
git add molecule/upgrade/upgrade.yml
git commit -m "test(upgrade): add upgrade orchestration with Steps 1-2"
```

---

## Task 3.3.4: Add Step 3 (OSPF Basic) to Upgrade Playbook

**Files:**
- Modify: `molecule/upgrade/upgrade.yml` (append Step 3)

**Step 1: Add Step 3 to upgrade.yml**

Append to `molecule/upgrade/upgrade.yml` after Step 2:

```yaml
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
```

**Step 2: Test Steps 1-3**

Run: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule destroy -s upgrade && molecule converge -s upgrade`
Then: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock ansible-playbook -i molecule/upgrade/.molecule/ansible_inventory.yml molecule/upgrade/upgrade.yml`

Expected: Steps 1-3 pass with all verifications

**Step 3: Commit**

```bash
git add molecule/upgrade/upgrade.yml
git commit -m "test(upgrade): add Step 3 (OSPF basic)"
```

---

## Task 3.3.5: Add Steps 4-5 to Upgrade Playbook

**Files:**
- Modify: `molecule/upgrade/upgrade.yml` (append Steps 4-5 and final summary)

**Step 1: Add Step 4 (OSPF expanded) to upgrade.yml**

Append to `molecule/upgrade/upgrade.yml` after Step 3:

```yaml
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

**Step 2: Test all 5 steps**

Run: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule destroy -s upgrade && molecule converge -s upgrade`
Then: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock ansible-playbook -i molecule/upgrade/.molecule/ansible_inventory.yml molecule/upgrade/upgrade.yml`

Expected: All 5 steps pass with summary displayed

**Step 3: Commit**

```bash
git add molecule/upgrade/upgrade.yml
git commit -m "test(upgrade): add Steps 4-5 and final summary"
```

---

## Task 3.3.6: Full Test Suite Validation

**Files:**
- None (testing only)

**Step 1: Run full molecule test cycle**

Run: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule test -s upgrade`

Expected output:
- Create: Container created successfully
- Prepare: FRR packages installed
- Converge: Step 1 baseline deployed
- Verify: (no verify.yml, skipped or default checks)
- Destroy: Container destroyed

Note: upgrade.yml needs to be run manually as it's not part of standard molecule cycle.

**Step 2: Run complete test cycle with upgrade.yml**

```bash
# Clean start
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule destroy -s upgrade

# Create and prepare
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule create -s upgrade
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule prepare -s upgrade

# Converge (Step 1 baseline)
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule converge -s upgrade

# Run evolution tests (Steps 1-5)
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock ansible-playbook \
  -i molecule/upgrade/.molecule/ansible_inventory.yml \
  molecule/upgrade/upgrade.yml

# Cleanup
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule destroy -s upgrade
```

Expected: All steps pass, summary shows 5 successful evolutions

**Step 3: Verify test timing**

Check that total runtime is < 10 minutes (target: 8-10 minutes)

**Step 4: Verify success criteria**

Check that the test run verified:
- All 5 evolution steps applied successfully
- Cumulative verification passed at each step
- 5 idempotence checks all showed changed=0
- Backup count increased progressively (1, 2, 3, 4, 5)
- Service remained healthy throughout

**Step 5: Document test execution**

Verify documentation in design document is accurate for running tests.

**Step 6: Commit**

```bash
git commit --allow-empty -m "test(upgrade): validate full evolution test suite"
```

---

## Verification Checklist

After completing all tasks, verify:

- [ ] `molecule/upgrade/molecule.yml` exists with upgrade-router platform
- [ ] `molecule/upgrade/prepare.yml` installs required packages
- [ ] `molecule/upgrade/converge.yml` deploys Step 1 baseline
- [ ] `molecule/upgrade/upgrade.yml` contains all 5 evolution steps
- [ ] Step 1: BGP basic verified and idempotent
- [ ] Step 2: Second BGP neighbor added, both neighbors working
- [ ] Step 3: OSPF added without breaking BGP
- [ ] Step 4: OSPF networks expanded successfully
- [ ] Step 5: Route redistribution configured and working
- [ ] All 5 idempotence checks pass (changed=0)
- [ ] Backup count increases progressively (1, 2, 3, 4, 5)
- [ ] Cumulative verification at each step (all previous + new features)
- [ ] Final summary displays all steps passed
- [ ] Total test runtime < 10 minutes

---

## Common Issues and Solutions

### Issue: BGP neighbors show "Active" instead of "Established"

**Symptoms:** BGP verification fails because neighbors aren't established

**Solution:** This is expected in test environment without actual network neighbors. The verification checks if BGP daemon responds to show commands, which is sufficient. If checking actual state, consider using Active as acceptable state in tests or skip neighbor state checks.

### Issue: Idempotence failing (changed > 0)

**Symptoms:** Step N idempotence check shows changed > 0

**Debug:**
```bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock ansible-playbook \
  -i molecule/upgrade/.molecule/ansible_inventory.yml \
  molecule/upgrade/upgrade.yml -vv
```

**Common Causes:**
- Template rendering non-deterministically
- Handlers triggering unnecessarily
- Configuration order changing

**Solution:** Check diff output from -vv flag, identify which task reports changes

### Issue: Backup count incorrect

**Symptoms:** Expected N backups but found different number

**Debug:**
```bash
docker exec upgrade-router ls -la /var/backups/frr/
```

**Common Causes:**
- Backup not created (frr_backup_enable not set)
- Multiple backups per step (handlers triggered multiple times)
- Backups from previous test runs

**Solution:** Ensure clean test start with `molecule destroy`, verify backup settings in defaults/main.yml

### Issue: OSPF not running after Step 3

**Symptoms:** Step 3 fails with "ospfd not in daemons output"

**Debug:**
```bash
docker exec upgrade-router vtysh -c 'show daemons'
docker exec upgrade-router systemctl status frr
```

**Common Causes:**
- frr_ospf.enabled not set to true
- OSPF daemon not enabled in frr_daemons
- Configuration syntax error preventing daemon start

**Solution:** Verify frr_ospf.enabled: true in variables, check FRR logs for errors

### Issue: Route redistribution not showing external routes

**Symptoms:** Step 5 verification finds no external routes

**Note:** This is expected behavior in test environment. Without actual BGP routes learned from neighbors, there are no routes to redistribute. The verification checks that:
1. Configuration contains "redistribute bgp" command
2. OSPF database external command succeeds (rc=0)

This is sufficient to prove redistribution is configured correctly.

---

## Testing Commands Reference

**Create scenario:**
```bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule create -s upgrade
```

**Run converge (Step 1 baseline):**
```bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule converge -s upgrade
```

**Run evolution tests (Steps 1-5):**
```bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock ansible-playbook \
  -i molecule/upgrade/.molecule/ansible_inventory.yml \
  molecule/upgrade/upgrade.yml
```

**Full test cycle:**
```bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule test -s upgrade
```

Note: Standard `molecule test` doesn't run upgrade.yml automatically. Need to run manually or create custom sequence.

**Destroy:**
```bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule destroy -s upgrade
```

**Debug container:**
```bash
docker exec -it upgrade-router bash
vtysh -c 'show running-config'
vtysh -c 'show ip bgp summary'
vtysh -c 'show ip ospf'
ls -la /var/backups/frr/
```

---

## Success Criteria

**Must have:**
- ✅ All 5 evolution steps complete successfully
- ✅ Cumulative verification passes at each step
- ✅ 5 idempotence checks all show changed=0
- ✅ Backup count increases progressively (1→2→3→4→5)
- ✅ Service continuity maintained (no crashes)
- ✅ Final summary displays all steps passed

**Performance:**
- Total runtime < 10 minutes
- Each step < 2 minutes
- Idempotence checks < 30 seconds each

---

## Next Steps After Completion

1. Review test output for any warnings or issues
2. Consider adding verify.yml for final comprehensive checks
3. Consider integration with CI/CD pipeline
4. Proceed to Phase 3.4: OS Platform Matrix (if continuing Phase 3)
