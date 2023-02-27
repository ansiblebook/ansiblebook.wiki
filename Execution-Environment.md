**Ansible Execution Environments**

One of the main architectural features that distinguishes Ansible Automation Platform 2.* from executing Ansible content on the command line, or from previous releases, is that containers are used. An _execution environment_ is a fancy term for a Python container with Ansible that can process a mounted volume with the [ansible_runner interface](https://ansible-runner.readthedocs.io/en/latest/execution_environments/)

**Standard Execution Environments**

There are three images by default:

- **ee-supported-rhel8** (1.45 GB) This image includes all supported collections, it's a (giga)bit bloated.
- **ee-minimal-rhel8** (286 MB) This image is a solid foundation for in-house customization, to tailor it for your needs.
- **ee-29-rhel8** This image uses Ansible 2.9, which is deprecated