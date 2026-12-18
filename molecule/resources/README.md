# Molecule Test Resources

This directory contains shared resources used across multiple molecule test scenarios.

## verify_helpers.yml

Reusable verification tasks for testing the FRRouting Ansible role.

### Available Helpers

| Helper Task | Purpose | Required Variables |
|------------|---------|-------------------|
| `frrouting_service` | Verify FRR service is running | None |
| `frrouting_health` | Verify FRR responds to vtysh commands | None |
| `frrouting_config_syntax` | Validate config file syntax | None |
| `frrouting_backup` | Verify backup directory and files exist | None |
| `frrouting_daemon` | Verify specific daemon is running | `daemon_name` |
| `frrouting_config_contains` | Verify config contains pattern | `config_pattern` |

### Usage

Include helpers in your scenario's `verify.yml`:

```yaml
---
- name: Verify FRR installation
  hosts: all
  tasks:
    # Verify FRR service is running
    - include_tasks: ../resources/tasks/verify_helpers.yml
      vars:
        verify_task: frrouting_service

    # Verify FRR health
    - include_tasks: ../resources/tasks/verify_helpers.yml
      vars:
        verify_task: frrouting_health

    # Verify config syntax
    - include_tasks: ../resources/tasks/verify_helpers.yml
      vars:
        verify_task: frrouting_config_syntax

    # Verify backup system
    - include_tasks: ../resources/tasks/verify_helpers.yml
      vars:
        verify_task: frrouting_backup

    # Verify BGP daemon is running
    - include_tasks: ../resources/tasks/verify_helpers.yml
      vars:
        verify_task: frrouting_daemon
        daemon_name: bgpd

    # Verify configuration contains specific text
    - include_tasks: ../resources/tasks/verify_helpers.yml
      vars:
        verify_task: frrouting_config_contains
        config_pattern: "router bgp 65000"
```

### Example: Complete Verification Playbook

```yaml
---
- name: Verify FRR setup
  hosts: all
  tasks:
    - name: Run all standard FRR verifications
      include_tasks: ../resources/tasks/verify_helpers.yml
      vars:
        verify_task: "{{ item }}"
      loop:
        - frrouting_service
        - frrouting_health
        - frrouting_config_syntax
        - frrouting_backup

    - name: Verify BGP daemon
      include_tasks: ../resources/tasks/verify_helpers.yml
      vars:
        verify_task: frrouting_daemon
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

Helper internal variables use `frrouting_test_` prefix to avoid conflicts:
- `frrouting_test_health_check`
- `frrouting_test_syntax_check`
- `frrouting_test_backup_dir`
- `frrouting_test_daemon_status`
- `frrouting_test_running_config`

This prevents variable collisions with scenario-specific vars.
