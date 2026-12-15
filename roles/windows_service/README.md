# windows_service

Read-only Windows service discovery role.

## Behavior

- Validates that `windows_service_operation=status`.
- Uses `ansible.windows.win_service_info`.
- Reports service name, display name, state, and startup mode where available.
- Supports a single requested service or full discovery.
- Returns `not_found` without failing when a requested service does not exist.
- Never starts, stops, restarts, or changes Windows services.

## Requirements

- Approved WinRM listener and transport
- Valid Windows authentication and authorization
- `ansible.windows` collection
- Network connectivity from the AAP execution environment
