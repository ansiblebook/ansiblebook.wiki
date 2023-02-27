A project has playbooks including roles that manage software systems based on a an inventory, basically a list of hosts and groups. An Ansible inventory can be sourced from a Git repository with a certain directory layout with YAML files. `group_vars` and `host_vars` are reserved names, they are read automatically when applicable.

**Inventory** is the model representation of Infrastructure it describes how all systems interrelate, rather than just managing one system at a time.

* Inventory contains groups of hosts
* DTAP is usually modeled with Inventories

![grouping infrastructure hosts](images/inventory.png)


