# Integration tests

Integration tests require approved Linux and Windows hosts. They must not access corporate production systems.

The safe local Linux behavior test requires no remote host:

```bash
ansible-playbook -i localhost, -c local tests/integration/linux_role.yml
```

It verifies missing-service handling and explicit rejection of unsupported operations.

For Linux:

```bash
ansible-playbook -i <approved-test-inventory> playbooks/connectivity/linux.yml
ansible-playbook -i <approved-test-inventory> playbooks/services/linux_status.yml
```

For Windows:

```bash
ansible-playbook -i <approved-test-inventory> playbooks/connectivity/windows.yml
ansible-playbook -i <approved-test-inventory> playbooks/services/windows_status.yml
```

Record the tested OS version, Ansible version, collection version, and any environment-specific limitations.
