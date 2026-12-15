# Contributing

## Development workflow

1. Create a focused branch.
2. Keep changes modular and security-first.
3. Add or update documentation with every functional change.
4. Run the checks listed in the README.
5. Never commit real inventories, credentials, internal DNS names, or production identifiers.

## Design rules

- Read-only behavior is the default.
- State-changing operations require explicit design review, approval, validation, and rollback analysis.
- Do not invent product-specific commands or APIs.
- Keep roles reusable and playbooks intentionally thin.
- Use supported Ansible modules.
- Fail clearly when an operation is unsupported.

## Pull requests

Include:

- Purpose and scope
- Security impact
- Tested platforms
- Validation commands and results
- Remaining assumptions or open questions
