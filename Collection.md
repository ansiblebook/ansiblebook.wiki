A Collection can be used to organize Playbooks, Roles and Plugins in one versioned package.
* Automation Hub distinguises: Certified Partner Collections & Community Collections
* Ansible bundles some collections, but you can specify dependence in a project file `collections/requirements.yml`:

```yaml
---
collections:
  - name: ansible.netcommon
  - name: ansible.posix
  - name: ansible.utils
  - name: ansible.windows
  - name: community.crypto
  - name: community.general
  - name: community.network
```