**Roles** are ways of automatically loading certain vars_files, executings tasks, and notifying handlers based on a known file structure.

As a general principle, automation with Ansible is build into roles. Roles are created around managing a certain function, tool or component. Examples are SSH, auditd or Postgres database management. A Role can be developed, tested & versioned independently. When you create a role, ite should get its own repository. 

* Tasks call idempotent Modules with Parameters
* Everything is sequentially ordered
* Handlers can be notified by tasks & will run at the end, once
* Grouping content by roles also allows easy sharing of roles with other users
* The central repository is [Ansible Galaxy](http://galaxy.ansible.com)