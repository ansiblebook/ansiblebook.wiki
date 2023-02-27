**Handlers** can be notified, by tasks, to execute once, when any of the tasks caused a change. This is typically used to restart services at the end of a play.

```yaml
---

- name: Restart sshd
  debug:
    msg: "checking /etc/ssh/sshd_config first"
  changed_when: true
  notify:
    - Check sshd configuration
    - Restart sshd - after config check

- name: Check sshd configuration
  become: true
  command: '/usr/sbin/sshd -t'
  register: sshd_config
  changed_when: "sshd_config.rc != 0"

- name: Restart sshd - after config check
  become: true
  service:
    name: sshd
    state: restarted

- name: Start RNG Entropy Gatherer
  become: true
  systemd:
    name: rngd
    state: restarted
    enabled: true

- name: Update crypto policies
  become: true
  command: update-crypto-policies
  notify: Restart sshd
```