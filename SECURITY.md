# Security policy

## Reporting

Report suspected vulnerabilities privately to the repository owner. Do not publish credentials or exploit details in public issues.

## Security boundaries

- No credentials, tokens, private keys, or certificates belong in this repository.
- AAP Credentials or Ansible Vault must manage secrets.
- Production execution requires approved RBAC, change control, and approval workflows.
- Read-only operations are the only supported operations in the MVP.
- Linux privilege escalation is optional and must use authorized `dzdo` configuration.
- WinRM configuration and Windows authorization remain the responsibility of the Windows administration team.
- IBM Workload Scheduler servers are not modified by this project.

## Safe handling

Do not add sample values that resemble real internal hostnames, IP addresses, URLs, usernames, or environment identifiers. Use reserved `.example` domains and clearly fictional names.
