An Ansible script. It specifies a list of plays and a collection of hosts to execute the plays against. A **Playbook** is a YAML file in the Project folder.

* Playbooks contain Plays for groups of hosts
* Plays contain tasks, or call main tasks from roles.
* Roles run tasks to converge to desired state
* A project can depend on external/shared roles with Requirements
* A playbook can run in several ways

![](images/playbook.png)