**Roles** are ways of automatically loading certain vars_files, executings tasks, and notifying handlers based on a known file structure.

* Tasks call idempotent Modules with Parameters
* Everything is sequentially ordered!
* Handlers can be notified by tasks & will run at the end, once
* A Role can be developed, tested & versioned independently
* Grouping content by roles also allows easy sharing of roles with other users
http://galaxy.ansible.com