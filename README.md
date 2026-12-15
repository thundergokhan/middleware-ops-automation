# middleware-ops-automation

[![CI](https://github.com/thundergokhan/middleware-ops-automation/actions/workflows/lint.yml/badge.svg)](https://github.com/thundergokhan/middleware-ops-automation/actions/workflows/lint.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

A production-minded Ansible automation framework for read-only Linux and Windows middleware operations.

> [!WARNING]
> This project is a generic open-source framework. Real corporate configurations, hostnames, credentials, internal URLs, and operational information must remain in approved internal repositories and systems.

## Current MVP

The initial release provides safe service discovery only:

- Linux service discovery with `ansible.builtin.service_facts`
- Windows service discovery with `ansible.windows.win_service_info`
- Separate Linux and Windows connectivity validation
- Structured output for host, operating system, requested service, status, operation, and errors
- Explicit rejection of unsupported operations
- Optional Linux `dzdo` validation
- Generic AAP, WinRM, and IBM Workload Scheduler integration guidance

The MVP does **not** start, stop, restart, reload, delete, or otherwise change service state.

## Architecture

```text
GitHub
  -> Ansible Automation Platform Project
     -> Job Template / Workflow
        -> Inventory + AAP Credentials + RBAC
           -> Linux (SSH / optional dzdo)
           -> Windows (WinRM)
```

Reusable roles contain discovery logic. Playbooks expose supported operations. AAP supplies credentials, approval, execution isolation, RBAC, and auditability.

## Supported platforms

| Platform | Initial scope |
| --- | --- |
| Linux | RHEL 8 and RHEL 9 discovery; other systemd or SysV environments may work but require validation |
| Windows | Discovery through a preconfigured WinRM endpoint |
| Execution | Ansible Automation Platform or a compatible Ansible control node |

No claim of production compatibility is made until the target environment has been validated.

## Requirements

- Ansible Core 2.16 or newer, below 2.19
- `ansible.windows` collection 2.x
- SSH access for Linux targets
- WinRM access for Windows targets
- AAP credentials and RBAC for production use
- Optional `dzdo` authorization for explicit privilege-escalation checks

Install development dependencies:

```bash
python -m pip install -r requirements-dev.txt
ansible-galaxy collection install -r requirements.yml
```

## Quick start

Copy the example inventories and replace placeholder values with approved internal inventory data. Never commit real credentials or production hostnames.

```bash
ansible-playbook -i inventories/examples/linux.example.yml playbooks/services/linux_status.yml
ansible-playbook -i inventories/examples/windows.example.yml playbooks/services/windows_status.yml
```

Query one service:

```bash
ansible-playbook -i inventories/examples/linux.example.yml \
  playbooks/services/linux_status.yml \
  -e 'operation=status' \
  -e 'service_name=sshd'
```

Validate connectivity without changing target state:

```bash
ansible-playbook -i inventories/examples/linux.example.yml playbooks/connectivity/linux.yml
ansible-playbook -i inventories/examples/windows.example.yml playbooks/connectivity/windows.yml
```

To validate an authorized `dzdo` path:

```bash
ansible-playbook -i inventories/examples/linux.example.yml \
  playbooks/connectivity/linux.yml \
  -e 'validate_dzdo=true'
```

## Operational interface

| Variable | Required | Default | Purpose |
| --- | --- | --- | --- |
| `operation` | No | `status` | Only `status` is supported in the MVP |
| `service_name` | No | empty | Query one service; empty discovers all visible services |
| `target_environment` | No | `not-set` | Human-readable environment label for audit output |
| `change_reference` | No | `not-set` | Change or incident reference for audit output |
| `confirmation` | No | `not-set` | Reserved for future state-changing operations |

Unsupported operations fail explicitly.

## Project structure

```text
inventories/examples/       fictional inventory examples
playbooks/connectivity/     read-only connection validation
playbooks/services/         read-only service discovery
roles/linux_service/        Linux discovery role
roles/windows_service/      Windows discovery role
docs/                       architecture and integration guides
tests/                      validation and integration guidance
.github/workflows/          safe CI checks
```

## Testing

```bash
yamllint .
ansible-lint
ansible-playbook --syntax-check -i inventories/examples/linux.example.yml playbooks/services/linux_status.yml
ansible-playbook --syntax-check -i inventories/examples/linux.example.yml playbooks/connectivity/linux.yml
ansible-playbook --syntax-check -i inventories/examples/windows.example.yml playbooks/services/windows_status.yml
ansible-playbook --syntax-check -i inventories/examples/windows.example.yml playbooks/connectivity/windows.yml
ansible-playbook -i localhost, -c local tests/integration/linux_role.yml
```

CI performs linting, syntax checks, and safe Linux role behavior tests. It does not prove RHEL or Windows compatibility; those require approved test hosts.

## Documentation

- [Architecture](docs/architecture.md)
- [AAP integration](docs/aap-integration.md)
- [Linux and dzdo](docs/linux-dzdo.md)
- [Windows and WinRM](docs/windows-winrm.md)
- [IBM Workload Scheduler](docs/tws-integration.md)
- [Security model](docs/security-model.md)
- [Development roadmap](docs/development-roadmap.md)
- [Contributing](CONTRIBUTING.md)
- [Security policy](SECURITY.md)

## Roadmap

Future modules may include WebLogic, JBoss/EAP, NGINX, Apache, IBM HTTP Server, IBM MQ, Couchbase, OpenShift, controlled cache operations, health checks, maintenance workflows, rolling restarts, and approved TWS integration. These are intentionally not included in the MVP.

## License

Apache License 2.0. See [LICENSE](LICENSE).
