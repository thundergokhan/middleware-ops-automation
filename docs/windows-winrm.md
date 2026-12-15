# Windows and WinRM

## Prerequisites

The authorized Windows administration process must configure:

- A WinRM listener
- Approved transport and authentication
- Firewall rules
- Windows policy and permissions
- Service-management rights
- AAP execution environment connectivity
- Certificate validation for HTTPS

This project does not enable WinRM, modify Group Policy, or change Windows security policy.

## Inventory variables

Example variables are documented in `inventories/examples/windows.example.yml`. Production credentials must come from AAP Credentials or approved secret management.

The following identities are distinct:

- Connection username
- Authentication method
- WinRM listener configuration
- Service-management authorization
- Application service account

## Troubleshooting

- Confirm DNS or approved endpoint resolution.
- Confirm the listener port and transport.
- Confirm firewall and network policy.
- Confirm certificate trust and hostname validation.
- Confirm authentication method and Kerberos/SPN or NTLM constraints.
- Confirm the account can query service information.
- Review Windows event logs and WinRM logs.
- Use a real Windows test host to validate behavior.
