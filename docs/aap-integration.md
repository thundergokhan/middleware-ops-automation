# Ansible Automation Platform integration

## Project setup

1. Create an AAP Project from the GitHub repository.
2. Select the repository branch approved for production.
3. Configure an Execution Environment containing Ansible Core and `ansible.windows`.
4. Add the example inventory structure as a source or maintain inventory in an approved internal source.
5. Attach Linux or Windows machine credentials.
6. Create separate Job Templates for Linux status, Windows status, and connectivity checks.
7. Restrict templates with RBAC and approval workflows.

## Job Templates

| Template | Playbook | Credentials |
| --- | --- | --- |
| Linux service status | `playbooks/services/linux_status.yml` | Linux machine credential |
| Windows service status | `playbooks/services/windows_status.yml` | Windows machine credential |
| Linux connectivity | `playbooks/connectivity/linux.yml` | Linux machine credential |
| Windows connectivity | `playbooks/connectivity/windows.yml` | Windows machine credential |

## Surveys and variables

Use surveys or approved extra variables for:

- `operation=status`
- optional `service_name`
- `target_environment`
- `change_reference`

Do not expose credentials in survey fields or job output.

## Execution Environment

Install dependencies from `requirements.yml`. The organization must validate the Ansible Core and collection versions used by its AAP version. This repository does not assume a specific controller release.

## Auditability

Record:

- User or service identity
- Template and revision
- Inventory
- Target host
- Operation and requested service
- Change reference
- Result and timestamp

Production execution must follow organizational approval and change-management requirements.
