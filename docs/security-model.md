# Security model

## Defaults

- Read-only operations only
- No global privilege escalation
- No hardcoded secrets
- No production inventory in source control
- Explicit failure for unsupported operations
- Structured output without secret values

## State-changing operations

Future state changes require:

- Explicit operation and scope
- Authorized identity
- Change reference
- Confirmation
- AAP RBAC and approval
- Documented risk and recovery limitations
- Target-specific validation

No fake rollback mechanism will be provided.

## Secret handling

Use AAP Credentials for production secrets. Ansible Vault may be used for suitable non-AAP development scenarios. Never print passwords, tokens, private keys, or certificates in logs.

## Destructive operations

Broad destructive commands are prohibited. Cache deletion or other destructive work requires strict scope validation and separate review.
