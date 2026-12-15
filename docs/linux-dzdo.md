# Linux and dzdo

## Identity model

| Identity | Purpose |
| --- | --- |
| SSH identity | Establishes the initial connection |
| Privilege escalation identity | Performs authorized elevated commands |
| Application service account | Runs the application and is not automatically used for automation |

`dzdo` behavior is not assumed to be identical to `sudo`. The target environment must validate the authorized policy and command rules.

## Configuration

Privilege escalation is disabled by default. Enable it only for a specific playbook or host group when required:

```yaml
ansible_become: true
ansible_become_method: dzdo
```

Do not set global `become: true`.

The MVP service discovery should not require elevated privileges unless target-specific validation proves otherwise.

## Validation

Run `playbooks/connectivity/linux.yml` with `validate_dzdo=true` only after authorization. This executes `/bin/true` through `dzdo`; it does not change target state.

## Troubleshooting

- Confirm SSH connectivity separately from privilege escalation.
- Verify the SSH identity is authorized by the target policy.
- Verify `dzdo` is installed and accessible.
- Confirm the escalation identity and policy.
- Review target-side authorization logs.
- Do not use broad wildcards or unrestricted command rules.
