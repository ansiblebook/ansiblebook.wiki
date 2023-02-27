Facts are simply things that are discovered about remote nodes. While they can be used in playbooks and templates just like variables, facts are things that are inferred, rather than set. Facts can be automatically discovered by Ansible when running plays with `gather_facts: true`. You never have to call this explicitly, it just runs, but rather disable it to save time. Setting `gather_facts: false` in a playbook allows this implicit fact gathering to be skipped. 

Collect facts when needed by executing the `setup:` module. You can tell ansible to collect only a subset of the full facts through the `gather_subset:` option, or by using `package_facts`  or service_facts`. 

```yaml
- name: Gather package facts
  ansible.builtin.package_facts:

- name: Assert package is installed
  ansible.builtin.assert:
    quiet: true
    that:
      - "'{{ package }}' {{ package_clause }} ansible_facts.packages"

- name: Gather service facts
  ansible.builtin.service_facts:

- name: Assert service absence
  when: desired_state == 'absent'
  ansible.builtin.assert:
    quiet: true
    that:
      - ansible_facts.services['{{ service }}'] is not defined

- name: Test the service
  when: desired_state == 'present'
  block:
    - name: Assert that service is OK
      ansible.builtin.assert:
        quiet: true
        that:
          - ansible_facts.services['{{ service~'.service' }}'].status == 'enabled'
          - ansible_facts.services['{{ service~'.service' }}'].state == 'running'
```




For the convenience of users who are switching from other configuration management systems, the fact module can also pull in facts from the ohai and facter tools if they are installed. These are fact libraries from Chef and Puppet, respectively.