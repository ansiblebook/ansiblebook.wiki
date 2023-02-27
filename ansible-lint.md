Ansible-lint was created by Will Thames as a static analysis tool for Ansible. It checks playbooks for practices and behavior that can potentially be improved. In particular it uses a directory with rules, implemented as Python scripts. You can program an extra directory with rules yourself if you want to check certain behavior.

ansible-lint can be installed with pip, but it is under active development. Therefore we usually pin the version and use the `.ansible-lint` configuration file: 

```yaml
---
skip_list:
  - experimental  # all rules tagged as experimental
```

[ansible-lint rules](https://ansible-lint.readthedocs.io/en/latest/default_rules/)