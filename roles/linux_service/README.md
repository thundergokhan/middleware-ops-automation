# linux_service

Read-only Linux service discovery role.

## Behavior

- Validates that `operation=status`.
- Uses `ansible.builtin.service_facts`.
- Reports discovered service names, states, sources, and statuses.
- Supports a single requested service or full discovery.
- Returns `not_found` without failing when a requested service does not exist.
- Never changes service state.

## Variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `linux_service_operation` | `status` | Only supported value |
| `linux_service_name` | empty | Optional service name |
| `linux_service_target_environment` | `not-set` | Audit label |
| `linux_service_change_reference` | `not-set` | Audit label |
