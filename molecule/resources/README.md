# Molecule Test Resources

This directory contains shared resources used across multiple molecule test scenarios.

## verify_helpers.yml

Reusable verification tasks for testing the FRRouting Ansible role.

### Available Helpers

| Helper Task | Purpose | Required Variables |
|------------|---------|-------------------|
| `frr_service` | Verify FRR service is running | None |
| `frr_health` | Verify FRR responds to vtysh commands | None |
| `frr_config_syntax` | Validate config file syntax | None |
| `frr_backup` | Verify backup directory and files exist | None |
| `frr_daemon` | Verify specific daemon is running | `daemon_name` |
| `frr_config_contains` | Verify config contains pattern | `config_pattern` |

### Usage

Include helpers in your scenario's `verify.yml`:

```yaml
---
- name: Verify FRR installation
  hosts: all
  tasks:
    # Verify FRR service is running
    - include_tasks: ../resources/verify_helpers.yml
      vars:
        verify_task: frr_service

    # Verify FRR health
    - include_tasks: ../resources/verify_helpers.yml
      vars:
        verify_task: frr_health

    # Verify config syntax
    - include_tasks: ../resources/verify_helpers.yml
      vars:
        verify_task: frr_config_syntax

    # Verify backup system
    - include_tasks: ../resources/verify_helpers.yml
      vars:
        verify_task: frr_backup

    # Verify BGP daemon is running
    - include_tasks: ../resources/verify_helpers.yml
      vars:
        verify_task: frr_daemon
        daemon_name: bgpd

    # Verify configuration contains specific text
    - include_tasks: ../resources/verify_helpers.yml
      vars:
        verify_task: frr_config_contains
        config_pattern: "router bgp 65000"
```

### Example: Complete Verification Playbook

```yaml
---
- name: Verify FRR setup
  hosts: all
  tasks:
    - name: Run all standard FRR verifications
      include_tasks: ../resources/verify_helpers.yml
      vars:
        verify_task: "{{ item }}"
      loop:
        - frr_service
        - frr_health
        - frr_config_syntax
        - frr_backup

    - name: Verify BGP daemon
      include_tasks: ../resources/verify_helpers.yml
      vars:
        verify_task: frr_daemon
        daemon_name: bgpd
```

### Benefits

✅ **DRY Principle** - Write verification logic once, use everywhere
✅ **Consistency** - All scenarios test the same way
✅ **Maintainability** - Update verification logic in one place
✅ **Readability** - Scenario verify.yml files are cleaner

### Adding New Helpers

When adding new helpers to `verify_helpers.yml`:

1. Use a clear `verify_task` identifier
2. Document required variables
3. Include success/fail messages
4. Use `changed_when: false` for check commands
5. Add to the table above
6. Add usage example

### Task Isolation

Each helper task uses when conditions to ensure:
- Only runs when `verify_task` matches
- No side effects on other tasks
- Can be safely mixed with scenario-specific tasks

### Variable Naming

Helper internal variables use `_frr_` prefix to avoid conflicts:
- `_frr_health_check`
- `_frr_syntax_check`
- `_frr_backup_dir`
- `_frr_daemon_status`
- `_frr_running_config`

This prevents variable collisions with scenario-specific vars.
