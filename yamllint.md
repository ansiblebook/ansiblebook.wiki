**Yaml Lint** checks for syntax validity of YAML files, but also for weirdness like key repetition and cosmetic problems such as lines length, trailing spaces, indentation, etc. Yamllint helps creating uniform YAML files, and that is very useful when you share code.  I typically create a config file for it so it works well with other linters.

```yaml
---
extends: default

rules:
  braces:
    max-spaces-inside: 1
    level: error
  document-start: enable
  document-end: enable
  key-duplicates: enable
  line-length: disable
  new-line-at-end-of-file: enable
  new-lines:
    type: unix
  trailing-spaces: enable
  truthy: enable
...
```

[yamllint rules](https://yamllint.readthedocs.io/en/stable/rules.html)