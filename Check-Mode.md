An optional mode when running a playbook. When check mode is enabled, and when Ansible executes a playbook, it will not make any changes to remote hosts. Instead, it will simply report whether each task would have changed the state of the host. Sometimes referred to as dry run mode.

```bash
ansible-playbook playbook.yml --check
```

Note: the `--diff` option is a perfect companion to `--check`.