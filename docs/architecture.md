# Architecture

## Execution model

1. AAP synchronizes the repository as a Project.
2. A Job Template selects a playbook, inventory, credentials, and approved RBAC.
3. The execution environment connects to Linux through SSH or Windows through WinRM.
4. A role performs read-only discovery and emits structured results.
5. AAP retains job output and audit information.

## Components

| Component | Responsibility |
| --- | --- |
| Playbooks | Define a supported operation and target group |
| Roles | Implement reusable discovery logic |
| Inventories | Describe hosts without containing secrets |
| AAP credentials | Store connection identities and secrets |
| AAP RBAC | Control who may execute which template |
| External scheduler | Trigger approved AAP execution without administering target hosts |

## Boundaries

- GitHub stores source code and documentation.
- AAP executes automation.
- The project does not manage AAP, Windows policy, or TWS servers.
- The MVP does not perform state-changing operations.
- Future modules must remain isolated behind explicit operations and approval controls.
