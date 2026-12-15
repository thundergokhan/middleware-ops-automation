# Integration tests

Integration tests require approved Linux and Windows hosts. They must not access corporate production systems.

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
