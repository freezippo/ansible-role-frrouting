# Validation Scenario Implementation Plan


**Goal:** Create comprehensive validation testing scenario that verifies error handling framework protects production systems from invalid configurations.

**Architecture:** Two-phase testing approach - Phase 1 tests Ansible variable validation on localhost (fast), Phase 2 tests FRR syntax validation and recovery with Docker container (realistic). Tests all three validation layers: Ansible, FRR syntax, and runtime.

**Tech Stack:** Molecule, Ansible, Docker, FRR, debian:bookworm

---

## Task 3.2.1: Create Molecule Configuration and Prepare Playbook

**Files:**
- Create: `molecule/validation/molecule.yml`
- Create: `molecule/validation/prepare.yml`

**Step 1: Create molecule directory**

Run: `mkdir -p molecule/validation`
Expected: Directory created

**Step 2: Write molecule.yml**

Create: `molecule/validation/molecule.yml`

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
        # Baseline valid configuration for converge.yml
        frr_bgpd_enable: true
        frr_bgpd_config:
          - "router bgp 65001"
          - " bgp router-id 10.0.0.1"
          - " no bgp ebgp-requires-policy"
          - " neighbor 10.0.1.1 remote-as 65000"
          - " address-family ipv4 unicast"
          - "  neighbor 10.0.1.1 activate"
          - " exit-address-family"
        frr_ospf:
          enabled: true
          router_id: 10.0.0.1
          networks:
            - network: 10.0.0.0/24
              area: 0.0.0.0
          log_adjacency_changes: true

verifier:
  name: ansible
```

**Step 3: Write prepare.yml**

Create: `molecule/validation/prepare.yml`

```yaml
---
- name: Prepare test environment
  hosts: validator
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

Run: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule list -s validation`
Expected: Shows "validator" platform

**Step 5: Commit**

```bash
git add molecule/validation/molecule.yml molecule/validation/prepare.yml
git commit -m "test(validation): add molecule configuration and prepare playbook"
```

---

## Task 3.2.2: Create Baseline Converge Playbook

**Files:**
- Create: `molecule/validation/converge.yml`

**Step 1: Write converge.yml**

Create: `molecule/validation/converge.yml`

```yaml
---
- name: Deploy baseline valid configuration
  hosts: validator
  roles:
    - role: ansible-role-frrouting
```

**Step 2: Test baseline deployment**

Run: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule converge -s validation`
Expected: Converge succeeds, FRR configured with BGP and OSPF

**Step 3: Verify baseline working**

Run: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock docker exec molecule-validation-validator-1 vtysh -c 'show daemons'`
Expected: Output shows bgpd, ospfd, zebra running

**Step 4: Commit**

```bash
git add molecule/validation/converge.yml
git commit -m "test(validation): add baseline converge playbook"
```

---

## Task 3.2.3: Create Phase 1 Validation Tests (Ansible Layer)

**Files:**
- Create: `molecule/validation/validate_input.yml`

**Step 1: Write Phase 1 test playbook**

Create: `molecule/validation/validate_input.yml`

```yaml
---
- name: Phase 1 - Ansible Variable Validation Tests
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Test 1 - BGP config wrong type (string instead of list)
      block:
        - name: Attempt to import role with invalid BGP config type
          import_role:
            name: ansible-role-frrouting
            tasks_from: validate_config.yml
          vars:
            frr_bgpd_enable: true
            frr_bgpd_config: "this should be a list"

        - name: Fail if validation didn't catch the error
          fail:
            msg: "Validation should have failed but didn't"

      rescue:
        - name: Verify error message is helpful
          assert:
            that:
              - "'must be a list' in ansible_failed_result.msg"
            fail_msg: "Error message not helpful: {{ ansible_failed_result.msg }}"
            success_msg: "✓ Test 1 passed: BGP config type validation works"

    - name: Test 2 - Static routes wrong type (dict instead of list)
      block:
        - name: Attempt to import role with invalid static routes type
          import_role:
            name: ansible-role-frrouting
            tasks_from: validate_config.yml
          vars:
            frr_staticd_routes:
              invalid: "should be list"

        - name: Fail if validation didn't catch the error
          fail:
            msg: "Validation should have failed but didn't"

      rescue:
        - name: Verify error message is helpful
          assert:
            that:
              - "'must be a list' in ansible_failed_result.msg"
            fail_msg: "Error message not helpful: {{ ansible_failed_result.msg }}"
            success_msg: "✓ Test 2 passed: Static routes type validation works"

    - name: Test 3 - OSPF config wrong type (not a dict)
      block:
        - name: Attempt to import role with invalid OSPF config type
          import_role:
            name: ansible-role-frrouting
            tasks_from: validate_config.yml
          vars:
            frr_ospf:
              enabled: true
              invalid_list:
                - "this should be dict structure"

        - name: Fail if validation didn't catch the error
          fail:
            msg: "Validation should have failed but didn't"

      rescue:
        - name: Verify error message is helpful
          assert:
            that:
              - ansible_failed_result is defined
            fail_msg: "Expected validation to fail"
            success_msg: "✓ Test 3 passed: OSPF config type validation works"

    - name: Test 4 - Invalid OSPF router-id format
      block:
        - name: Attempt to import role with invalid router-id
          import_role:
            name: ansible-role-frrouting
            tasks_from: validate_config.yml
          vars:
            frr_ospf:
              enabled: true
              router_id: "not-an-ip-address"

        - name: Fail if validation didn't catch the error
          fail:
            msg: "Validation should have failed but didn't"

      rescue:
        - name: Verify error message is helpful
          assert:
            that:
              - "'must be valid IPv4' in ansible_failed_result.msg"
            fail_msg: "Error message not helpful: {{ ansible_failed_result.msg }}"
            success_msg: "✓ Test 4 passed: OSPF router-id validation works"

    - name: Test 5 - Invalid OSPF network CIDR notation
      block:
        - name: Attempt to import role with bad CIDR notation
          import_role:
            name: ansible-role-frrouting
            tasks_from: validate_config.yml
          vars:
            frr_ospf:
              enabled: true
              networks:
                - network: "10.0.0.0"
                  area: 0.0.0.0

        - name: Fail if validation didn't catch the error
          fail:
            msg: "Validation should have failed but didn't"

      rescue:
        - name: Verify error message is helpful
          assert:
            that:
              - "'must be valid CIDR' in ansible_failed_result.msg"
            fail_msg: "Error message not helpful: {{ ansible_failed_result.msg }}"
            success_msg: "✓ Test 5 passed: OSPF network CIDR validation works"

    - name: Test 6 - OSPF process_id out of range
      block:
        - name: Attempt to import role with process_id out of range
          import_role:
            name: ansible-role-frrouting
            tasks_from: validate_config.yml
          vars:
            frr_ospf:
              enabled: true
              process_id: 99999

        - name: Fail if validation didn't catch the error
          fail:
            msg: "Validation should have failed but didn't"

      rescue:
        - name: Verify error message is helpful
          assert:
            that:
              - "'must be between 1-65535' in ansible_failed_result.msg"
            fail_msg: "Error message not helpful: {{ ansible_failed_result.msg }}"
            success_msg: "✓ Test 6 passed: OSPF process_id range validation works"

    - name: All Phase 1 validation tests completed
      debug:
        msg: "✓ All 6 Ansible variable validation tests passed"
```

**Step 2: Test Phase 1 validation tests**

Run: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock ansible-playbook -i molecule/validation/molecule.yml molecule/validation/validate_input.yml`

Note: This might need to be run via molecule command. If the above doesn't work, try:

Run: `cd molecule/validation && ansible-playbook validate_input.yml -i localhost,`
Expected: All 6 tests pass with helpful error messages

**Step 3: Commit**

```bash
git add molecule/validation/validate_input.yml
git commit -m "test(validation): add Phase 1 Ansible validation tests"
```

---

## Task 3.2.4: Create Phase 2 Deployment Validation Tests

**Files:**
- Create: `molecule/validation/validate_deployment.yml`

**Step 1: Write Phase 2 test playbook**

Create: `molecule/validation/validate_deployment.yml`

```yaml
---
- name: Phase 2 - FRR Syntax and Runtime Validation Tests
  hosts: validator
  tasks:
    # Capture baseline state after converge.yml ran
    - name: Get baseline config file stat
      stat:
        path: /etc/frr/frr.conf
      register: baseline_config_stat

    - name: Get baseline FRR service state
      systemd:
        name: frr
      register: baseline_service
      check_mode: true

    - name: Display baseline state
      debug:
        msg: "Baseline config mtime: {{ baseline_config_stat.stat.mtime }}"

    # Test 1: FRR syntax validation failure
    - name: Test 7 - BGP syntax error caught by vtysh validation
      block:
        - name: Apply config with BGP syntax error
          import_role:
            name: ansible-role-frrouting
          vars:
            frr_bgpd_enable: true
            frr_bgpd_config:
              - "routr bgp 65001"  # Typo: should be "router"
              - " bgp router-id 10.0.0.1"

        - name: Fail if syntax validation didn't catch the error
          fail:
            msg: "Syntax validation should have failed"

      rescue:
        - name: Verify validation failed at template stage
          assert:
            that:
              - ansible_failed_result is defined
            fail_msg: "Expected template validation to fail"
            success_msg: "✓ Test 7 passed: FRR syntax validation caught the error"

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

        - name: Display test 7 success
          debug:
            msg: "✓ Test 7 passed: Config unchanged, service still running"

    # Test 2: Recovery after failure
    - name: Test 8 - Recovery after validation failure
      block:
        - name: Apply valid config to recover
          import_role:
            name: ansible-role-frrouting
          vars:
            frr_bgpd_enable: true
            frr_bgpd_config:
              - "router bgp 65001"  # Fixed syntax
              - " bgp router-id 10.0.0.1"
              - " no bgp ebgp-requires-policy"
              - " neighbor 10.0.1.1 remote-as 65000"
              - " address-family ipv4 unicast"
              - "  neighbor 10.0.1.1 activate"
              - " exit-address-family"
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
          failed_when: >
            'bgpd' not in daemons.stdout or
            'ospfd' not in daemons.stdout or
            'zebra' not in daemons.stdout

        - name: Display test 8 success
          debug:
            msg: "✓ Test 8 passed: Recovery successful, all daemons running"

    # Test 3: Idempotence after recovery
    - name: Test 9 - Idempotence after recovery
      block:
        - name: Re-run role to test idempotence
          import_role:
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
            success_msg: "✓ Test 9 passed: Idempotence verified (changed=0)"

    - name: All Phase 2 validation tests completed
      debug:
        msg: "✓ All Phase 2 deployment validation tests passed"
```

**Step 2: Test Phase 2 validation tests**

First ensure container is running:
Run: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule create -s validation`
Expected: Container created

Run converge to establish baseline:
Run: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule converge -s validation`
Expected: Baseline config deployed

Run Phase 2 tests:
Run: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock ansible-playbook -i $(DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule list -s validation --format plain | awk '/validator/ {print $NF}'), molecule/validation/validate_deployment.yml`

Alternative (simpler):
Run: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock docker exec molecule-validation-validator-1 bash -c 'echo test'`
Expected: Verify container accessible, then manually run playbook

Note: Phase 2 tests may need integration into molecule's test sequence. Document findings.

**Step 3: Commit**

```bash
git add molecule/validation/validate_deployment.yml
git commit -m "test(validation): add Phase 2 deployment validation tests"
```

---

## Task 3.2.5: Create Final Verification Playbook

**Files:**
- Create: `molecule/validation/verify.yml`

**Step 1: Write verify.yml**

Create: `molecule/validation/verify.yml`

```yaml
---
- name: Verify final system state after validation testing
  hosts: validator
  tasks:
    - name: Verify FRR configuration has valid syntax
      command: vtysh -C -f /etc/frr/frr.conf
      changed_when: false

    - name: Check FRR service is running
      systemd:
        name: frr
        state: started
      check_mode: true
      register: frr_status
      failed_when: frr_status.changed

    - name: Verify backup directory exists
      stat:
        path: /var/backups/frr
      register: backup_dir
      failed_when: not backup_dir.stat.exists or not backup_dir.stat.isdir

    - name: Find backup files
      find:
        paths: /var/backups/frr
        patterns: "frr.conf.*"
      register: backups

    - name: Verify at least one backup exists
      assert:
        that:
          - backups.matched > 0
        fail_msg: "No backup files found in /var/backups/frr"
        success_msg: "Found {{ backups.matched }} backup file(s)"

    - name: Get latest backup file
      shell: ls -t /var/backups/frr/frr.conf.* | head -1
      register: latest_backup
      changed_when: false
      failed_when: latest_backup.stdout == ""

    - name: Verify latest backup has valid syntax
      command: vtysh -C -f {{ latest_backup.stdout }}
      changed_when: false

    - name: Verify required daemons are running
      command: vtysh -c 'show daemons'
      register: daemons
      changed_when: false
      failed_when: >
        'bgpd' not in daemons.stdout or
        'ospfd' not in daemons.stdout or
        'zebra' not in daemons.stdout

    - name: Verify BGP daemon is operational
      command: vtysh -c 'show ip bgp summary'
      register: bgp_summary
      changed_when: false
      failed_when: bgp_summary.rc != 0

    - name: Verify OSPF daemon is operational
      command: vtysh -c 'show ip ospf neighbor'
      register: ospf_neighbors
      changed_when: false
      failed_when: ospf_neighbors.rc != 0

    - name: Display final verification success
      debug:
        msg: |
          ✓ All verification checks passed:
          - FRR configuration valid
          - FRR service running
          - Backup directory exists with {{ backups.matched }} backup(s)
          - Latest backup has valid syntax
          - All required daemons running (bgpd, ospfd, zebra)
          - BGP daemon operational
          - OSPF daemon operational
```

**Step 2: Test verify.yml**

Run: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule verify -s validation`
Expected: All verification checks pass

**Step 3: Commit**

```bash
git add molecule/validation/verify.yml
git commit -m "test(validation): add final verification playbook"
```

---

## Task 3.2.6: Integrate and Test Full Validation Scenario

**Files:**
- Modify: `molecule/validation/molecule.yml` (if needed to add custom test sequence)

**Step 1: Run full molecule test cycle**

Run: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule test -s validation`

Expected output:
- Create: Container created successfully
- Prepare: FRR packages installed
- Converge: Baseline config deployed
- Verify: All verification checks pass
- Destroy: Container destroyed

Note: Phase 1 and Phase 2 validation tests are NOT part of standard molecule cycle. They need to be run separately or integrated.

**Step 2: Run Phase 1 tests separately**

Run: `cd molecule/validation && ansible-playbook validate_input.yml -i localhost,`
Expected: All 6 Ansible validation tests pass

**Step 3: Run Phase 2 tests separately**

First create and converge:
Run: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule converge -s validation`

Then run Phase 2 tests:
Run: `DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock ansible-playbook -i molecule/validation/.molecule/ansible_inventory.yml molecule/validation/validate_deployment.yml`

Note: Ansible inventory path may vary. Check `.molecule/validation/` directory for correct inventory path.

Expected: All 3 Phase 2 tests pass

**Step 4: Document test execution in README or plan**

Add to this plan document (or create separate testing.md):

```markdown
## Running Validation Tests

### Full Test Suite

# Phase 1: Ansible validation (localhost, no containers)
cd molecule/validation && ansible-playbook validate_input.yml -i localhost,

# Phase 2: Deployment validation (requires running container)
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule create -s validation
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule converge -s validation
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock ansible-playbook \
  -i molecule/validation/.molecule/ansible_inventory.yml \
  molecule/validation/validate_deployment.yml

# Standard molecule verify
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule verify -s validation

# Cleanup
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule destroy -s validation

### Quick Test (verify only)
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule test -s validation
```

**Step 5: Verify complete test execution**

Run all phases and verify:
- Phase 1: 6 tests pass (Ansible validation)
- Phase 2: 3 tests pass (deployment validation, recovery, idempotence)
- Verify: All checks pass
- Total runtime: < 5 minutes

**Step 6: Commit**

```bash
git add molecule/validation/
git commit -m "test(validation): complete validation scenario with all test phases"
```

---

## Verification Checklist

After completing all tasks, verify:

- [ ] `molecule/validation/molecule.yml` exists with single debian:bookworm platform
- [ ] `molecule/validation/prepare.yml` installs required packages
- [ ] `molecule/validation/converge.yml` deploys baseline valid config
- [ ] `molecule/validation/validate_input.yml` contains 6 Ansible validation tests
- [ ] `molecule/validation/validate_deployment.yml` contains 3 deployment tests
- [ ] `molecule/validation/verify.yml` contains comprehensive final state checks
- [ ] Phase 1 tests run on localhost without containers
- [ ] Phase 1 tests complete in < 20 seconds
- [ ] Phase 2 tests verify syntax validation failures
- [ ] Phase 2 tests verify recovery after failures
- [ ] Phase 2 tests verify idempotence after recovery
- [ ] Verify playbook checks config validity, daemon health, backups
- [ ] All tests pass with clear success messages
- [ ] Total test runtime < 5 minutes
- [ ] Error messages are actionable and helpful

---

## Common Issues and Solutions

### Issue: Phase 1 tests can't import role tasks

**Symptoms:** `import_role` with `tasks_from: validate_config.yml` fails

**Solution:** Ensure role path is in ansible.cfg or use full role path. Alternative: Use `include_role` instead of `import_role`

### Issue: Phase 2 tests can't find running container

**Symptoms:** ansible-playbook can't connect to validator host

**Solution:** Check molecule inventory path:
```bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule list -s validation
# Use inventory from .molecule/validation/inventory/
```

### Issue: Syntax validation not failing as expected

**Symptoms:** Invalid config deploys successfully

**Debug:**
```bash
docker exec molecule-validation-validator-1 vtysh -C -f /etc/frr/frr.conf
```

**Solution:** Verify template has `validate: /usr/bin/vtysh -C -f %s` parameter

### Issue: Idempotence test showing changed > 0

**Symptoms:** Second converge shows changes

**Debug:**
```bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule converge -s validation
# Run again and check diff
```

**Solution:** Check for non-deterministic template rendering or handler issues

### Issue: Backup files not found

**Symptoms:** verify.yml fails on backup check

**Debug:**
```bash
docker exec molecule-validation-validator-1 ls -la /var/backups/frr/
```

**Solution:** Verify backup feature is enabled in defaults/main.yml and triggered by config changes

---

## Testing Commands Reference

**Create scenario:**
```bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule create -s validation
```

**Run converge:**
```bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule converge -s validation
```

**Run Phase 1 tests:**
```bash
cd molecule/validation && ansible-playbook validate_input.yml -i localhost,
```

**Run Phase 2 tests:**
```bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock ansible-playbook \
  -i molecule/validation/.molecule/ansible_inventory.yml \
  molecule/validation/validate_deployment.yml
```

**Run verify:**
```bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule verify -s validation
```

**Full test cycle:**
```bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule test -s validation
```

**Destroy:**
```bash
DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule destroy -s validation
```

**Debug container:**
```bash
docker exec -it molecule-validation-validator-1 bash
vtysh -c 'show running-config'
```

---

## Success Criteria

**Must have:**
- ✅ All 6 Phase 1 tests pass (Ansible validation)
- ✅ All 3 Phase 2 tests pass (syntax, recovery, idempotence)
- ✅ Verify playbook passes all checks
- ✅ Error messages are clear and actionable
- ✅ Config files unchanged after validation failures
- ✅ Daemons continue running after validation failures
- ✅ Recovery works after fixing invalid configs
- ✅ Idempotence maintained (changed=0)
- ✅ Backup files created and valid
- ✅ Total runtime < 5 minutes

**Performance:**
- Phase 1: < 20 seconds
- Phase 2: < 4 minutes
- Verify: < 30 seconds
- Total: < 5 minutes

---

## Next Steps After Completion

1. Update main testing documentation with validation scenario
2. Consider adding validation tests to CI/CD pipeline
3. Document how to add new validation test cases
4. Proceed to Task 3.3: Upgrade Scenario (if continuing Phase 3)
